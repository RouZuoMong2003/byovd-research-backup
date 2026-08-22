# BYOVD 系列驱动技术情报分析

> 数据源：BYOVD 技术文章合集
> 分析日期：2026-08-22
> 视角：威胁情报 / 防御 / 威胁狩猎（非攻击利用）
> 原始声明：三篇均含风险提示

---

## 一、总览

| 维度 | 文章1 | 文章2 | 文章3 |
|------|-------|-------|-------|
| 发布时间 | 2026-07-28 | 2026-07-31 | 2026-08-18 |
| 驱动文件名 | mtxC9CB.sys | LECOMAx64.sys | RootLaser.sys |
| 签名年份 | 2013（老签名仍可加载） | 2007-05-10 | Adlice Software（SpcSpOpusInfo） |
| 核心能力 | 物理内存映射读写 | 物理内存映射读写（复杂） | 多功能：杀进程/强删文件/读写内存 |
| 映射机理 | ZwMapViewOfSection | MmMapIoSpace+IoAllocateMdl+MmMapLockedPagesSpecifyCache | 直接内核虚拟地址读写 |
| 设备链接名 | DosMtxVxd | LECOMA64_2 | RootLaser |
| 风险等级 | 🟠 中高（任意物理内存读写） | 🟠 中高（任意物理内存读写） | 🟡 中（多功能但单写≤8字节，有偏移坑） |

**一句话定论**：三篇共同点在——利用「签名老旧但仍被 Windows 接受加载」的合法驱动，绕过 HVCI/EDR 的内核保护，获得任意物理/内核内存读写能力。这是 BYOVD 攻击链最典型的「借壳」手法。

---

## 二、各驱动 IOC 与能力明细

### 2.1 mtxC9CB.sys（2026-07-28）
- **SHA256**：`0414c0d5bb6ddbcc84b3d59ce411acf1ed8b17d17054c6192e0a7594b5146d60`
- **设备链接**：`DosMtxVxd`（IoCreateDevice 创建，对进程权限无限制）
- **映射 IOCTL**：`0x9C40644C`（Map / ZwMapViewOfSection）、`0x9C406450`（Unmap / ZwUnmapViewOfSection）
- **请求结构**：
  ```c
  typedef struct _MAP_REQ {
      PVOID PhysicalAddress;
      ULONG Size;
      ULONG Flags;   // 仅读写时填 0
  } MAP_REQ, *PMAP_REQ;
  ```
- **输出**：8 字节映射后的用户态虚拟地址
- **特点**：校验了输入/输出长度（比部分国产显卡驱动严谨），但通过 Section 映射方式读写物理内存
- **关联**：作者仓库  含 PGRHostControl 同类实现

### 2.2 LECOMAx64.sys（2026-07-31）
- **SHA256**：`0f2dff4116a84241d8cafe534b63454fb4ea26272da8977be03670701ec6631c`
- **设备名**：`LECOMA64_2`
- **Map IOCTL**：`0x80002003u`
- **请求结构**（应用层）：
  ```c
  typedef struct _INPUT_REQ {  // sizeof=0x20
      PVOID PhysAddr;  // +0x00
      ULONG Mode2;     // +0x08
      ULONG Mode1;     // +0x0C
      ULONG Size;      // +0x10
      ULONG Type;      // +0x14  -> 驱动核心控制标志 InternalFlags
      ULONG Flags;     // +0x18
      ULONG Quota;     // +0x1C
  } INPUT_REQ, *PINPUT_REQ;
  ```
- **内部三分支**（受 `InternalFlags` 控制）：
  - `==2`：物理内存 DMA 映射（MmMapIoSpace 分支）
  - `==1`：设备指令控制分支（含 64 位扩展配额）
  - 其他：简易低字读写分支
- **特点**：映射实现经 `sub_11520` / `sub_11420`，用 Pool 保存局部结构，逻辑复杂；输入经 `sub_11010` 转换为内核内部请求类型。输出同样为映射地址。

### 2.3 RootLaser.sys（2026-08-18）
- **SHA256**：`85b69f4e518c66b8ba7154ecb1ac1e8791dfe2fdf1e20b7c3a707f59639ac10d`
- **签名主体**：SpcSpOpusInfo / Adlice Software
- **创建设备**：IoCreateDeviceSecure（注意利用权限控制）
- **IOCTL 功能表**：
  | IOCTL | 功能 |
  |-------|------|
  | `0x22E044u` | Kill Non-PPL Process（结束非 PPL 进程，需 Magic `0xEE00AA77`） |
  | `0x22e04cu` | Force Delete File（强制删除文件） |
  | `0x22e050u` | Read Kernel Virtual Memory（读内核虚拟内存） |
  | `0x22e014u` | Write Max 8 Bytes（最多写 8 字节） |
- **请求结构要点**：
  - 杀进程：`Magic=0xEE00AA77` + `ProcessId`
  - 强删：`Magic=0xEE00AA77` + `PathByteLen` + `WCHAR FilePath[1]`
  - 读：`ReadAddress` + `ReadSize`
  - 写：有偏移坑——`Index=0` 时实际写 `WriteAddress + 0x70`（疑似原软件设计残留，提权写 Token 时需 `-0x70` 才是正确偏移）
- **局限**：杀进程用 ZwTerminateProcess 但有保护进程校验，无法结束 PPL；写单次 ≤8 字节
- **关联**：强删写法与 IMFForceDelete.sys 极相似（作者前文）

---

## 三、共性规律与攻击链定位

1. **绕过内核保护的「合法通道」**：三个驱动均有有效签名（虽老旧），在默认配置下可直接 `CreateService`/`sc create` 加载，绕过 PatchGuard/HVCI 对未签名代码的拦截。
2. **能力收敛到「任意内存读写」**：前两者是直接的物理内存映射，后者是内核虚拟地址读写——三者都足以实现令牌窃取（Token Stealing）、PID 伪装、注册表/文件落地后的持久化清理。
3. **多功能化趋势**：RootLaser 显示近年 BYOVD 从「单一读写」演进为「读写+进程+文件」一体化工具箱，利于完整攻击链（提权→清痕→删防护）。
4. **签名年龄即漏洞窗口**：2013/2007 签名仍被接受，说明微软易受攻击驱动阻止列表（Vulnerable Driver Blocklist / 相关 CI 策略）未覆盖或用户端未启用。

---

## 四、防御 / 威胁狩猎视角

| 防御点 | 具体措施 |
|--------|----------|
| **驱动阻止列表** | 启用 Windows 易受攻击驱动阻止列表（HVCI + 内存完整性 + 驱动阻止策略）；将上表 SHA256 加入自定义 CI 策略黑名单 |
| **强制完整性检查** | 开启 HVCI / 内存完整性，阻断未签名驱动加载 |
| **EDR 检测** | 监控 `CreateService`/`NtLoadDriver` 加载上述 SHA256；监控 `ZwMapViewOfSection`/`MmMapIoSpace` 异常映射；监控设备名 `DosMtxVxd`/`LECOMA64_2`/`RootLaser` 的 `CreateFile` |
| **IOCTL 狩猎** | 告警上述特征 IOCTL 码（`0x9C40644C`/`0x80002003`/`0x22E044`/`0x22e04c`/`0x22e050`/`0x22e014`） |
| **Magic 特征** | 进程/文件请求含 `0xEE00AA77` 魔数，可作 YARA/EDR 规则信号 |
| **签名审计** | 定期盘点加载驱动签名时间戳，对 2010 年前签名重点复核 |

---

## 五、关联仓库与延伸阅读
- 作者 BYOVD 利用仓库：` PGRHostControl 读写验证）
- 同系列前文：IMFForceDelete.sys（强制删除文件，写法与 RootLaser 强删相似）
- 同系列：PGRHostControl（Section 映射读写驱动）

---

## 六、合规提醒
本文仅作技术情报与防御研究汇总。任何将上述驱动用于无授权系统的加载、提权、反取证操作均属违法，不在本分析范围。
