# BYOVD 驱动样本分类清单

> 来源：BYOVD 技术文章合集（36 篇）| 整理日期 2026-08-22

## 一、已收集样本（SHA256 与文章一致）

| 篇 | 驱动 | 分类 | 大小 | SHA256 前缀 | 源文件 |
|----|------|------|------|------------|--------|
| 001 | CorMem.sys | 内存读写驱动 | 77616 B | 40c855d20d497823 | Cormem.sys |
| 002 | BiosToolCommonDriver.sys | 内存读写驱动 | 48352 B | 177227f68cc28ee7 | FDMCJHJYXZITI.sys |
| 003 | BootRepair.sys | 进程终结Killer | 30320 B | 5ab36c116767eaae | BootRepair.sys |
| 005 | chinese_cheat_driver.sys | 内存读写驱动 | 23712 B | 4f412f9aa89994cd | chinese_cheat_driver.sys |
| 007 | WinHwDriver.sys | 内存读写驱动 | 56088 B | 5b204e0a24b5ea67 | SysFile_X64.sys |
| 009 | PGRHostControl.sys | 内存读写驱动 | 24824 B | 4b0e9834dd672e4c | PGRHostControl.sys |
| 010 | GGProtect64.sys | 进程终结Killer | 167592 B | 0aa69aee93c6be9b | GGProtect64.sys |
| 011 | ProcessCtr.sys | 进程终结Killer | 44440 B | d64eeb940daffdc8 | ProcessCtr.sys |
| 012 | KSLD.sys | 内存读写驱动 | 82352 B | 224fec726efabd57 | KSLD.sys |
| 015 | ardrv.sys | 进程终结Killer | 17744 B | 07c5209bf83065fe | ardrv.sys |
| 016 | WinNotify.sys | 内存读写驱动 | 26760 B | 4dc3a03a046c210a | signeddrv.sys |
| 017 | WinMsrDev.sys | 内存读写驱动 | 40432 B | 7023f08c9f99076a | WinMsrDev.sys |
| 017 | WinRing0_1_2_0.sys | 内存读写驱动 | 28736 B | 112ee87cfefad8b0 | AsusWinRing0.sys |
| 018 | MyPortIO_x64.sys | 内存读写驱动 | 29184 B | 18bf6cf0224a4105 | MyPortIO_x64.sys |
| 019 | HWAuidoOs2Ec.sys | 进程终结Killer | 33216 B | 90d2e9e994ed8e96 | HWAuidoOs2Ec.sys |
| 022 | KSLDriver_2011.sys | 进程终结Killer | 35664 B | d5764d24e78914ab | KSLDriver_2011.sys |
| 023 | HardwareMon-x86.sys | 内存读写驱动 | 29344 B | 14807ce592bf8f12 | HardwareMon-x86.sys |
| 024 | ktapi.sys | 内存读写驱动 | 14288 B | 7ee17efef04bb7c9 | ktapi.sys |
| 027 | mtxC9CB.sys | 内存读写驱动 | 20744 B | 0414c0d5bb6ddbcc | mtxC9CB.sys |
| 028 | LECOMAx64.sys | 内存读写驱动 | 18192 B | 0f2dff4116a84241 | LECOMAx.SYS |
| 030 | HP_SWTOOLS_DRIVER.sys | 内存读写驱动 | 19128 B | bf07c46effde8b6b | HP_WKS_SWTOOLS_DRIVER.sys |
| 031 | DCRCVDrv.sys | 进程终结Killer | 141240 B | 87e8d39db624f37d | DCRCVDrv.sys |
| 032 | zntport.sys | 内存读写驱动 | 23144 B | c653fe66aeb61708 | zntport.sys |
| 033 | KKYUM.sys | 内存读写驱动 | 26768 B | 72bd55f4459c992b | KKYUM.sys |
| 035 | RootLaser.sys | 多功能驱动 | 43192 B | 85b69f4e518c66b8 | RootLaser.sys |
| 020 | IMFForceDelete.sys ⚠️替代版 | 文件操作驱动 | 34192 B | 80903cfa7cf75d51 | IObit 9.0.2.514 安装包提取 |

> ⚠️ 020 IMFForceDelete.sys 为**同源替代版本**（IObit Malware Fighter 9.0.2.514 提取，win10_amd64 构建）。文章/LOLDrivers 分析的目标哈希为 `ef4e4b88`（2022-08-02 编译的 win7_amd64 构建，20,856 B），该精确版本未能在公开渠道获得；替代版功能一致（IOCTL 0x8016E000 强删任意文件）。

## 二、待获取样本（文章分析但未找到精确哈希版本）

| 篇 | 驱动 | SHA256 前缀 | 备注 |
|----|------|------------|------|

## 三、目录结构

### 01_内存读写驱动 (17 个)
- 001_CorMem.sys
- 002_BiosToolCommonDriver.sys
- 005_chinese_cheat_driver.sys
- 007_WinHwDriver.sys
- 009_PGRHostControl.sys
- 012_KSLD.sys
- 016_WinNotify.sys
- 017_WinMsrDev.sys
- 017_WinRing0_1_2_0.sys
- 018_MyPortIO_x64.sys
- 023_HardwareMon-x86.sys
- 024_ktapi.sys
- 027_mtxC9CB.sys
- 028_LECOMAx64.sys
- 030_HP_SWTOOLS_DRIVER.sys
- 032_zntport.sys
- 033_KKYUM.sys
### 02_进程终结Killer (7 个)
- 003_BootRepair.sys
- 010_GGProtect64.sys
- 011_ProcessCtr.sys
- 015_ardrv.sys
- 019_HWAuidoOs2Ec.sys
- 022_KSLDriver_2011.sys
- 031_DCRCVDrv.sys
### 03_多功能驱动 (1 个)
- 035_RootLaser.sys
### 04_文件操作驱动 (1 个)
- 020_IMFForceDelete.sys
## 四、专辑专文提及但未收录精确版本的样本

以下驱动在专辑中有专文分析，但未找到与文章 SHA256 完全一致的公开样本（部分因 LOLDrivers 下载接口失效、样本过新或为厂商私有）：

| 篇 | 驱动 | SHA256 前缀 | 背景 | 可尝试获取渠道 |
|----|------|------------|------|---------------|
| 021 | MonProcessEX.sys | 72d0b5615b996cbb | HONOR 荣耀 MagicAnimation/PCManager 驱动（2026-02 新编译） | 需荣耀最新 PCManager 安装包提取（官网机型驱动） |
| 026 | RwDrv.sys | d969845ef6acc8e5 | RW-Everything，APT28 常用，CVE-2007-5633 | Rw.exe 内嵌加密存储；ThrottleStop 历代均用 WinRing0 非 RwDrv；MalwareBazaar 代理 401 |
| 029 | wifis.sys | 00833dd6f61e768e | 驱动加载器（设备 wifis，IOCTL 0x222000） | 冷门，暂无线索 |
| 034 | GPU-Z-v8.sys | 999cf056a298cfce | GPU-Z 临时驱动名（WinRing0 变体） | GPU-Z 运行目录提取 |
| 036 | fsdevdr0.sys | 82c099187a84c907 | WinPmem-4.0.rc1 相关恶意变体（Pdb 指向 WinPmem kernel） | winpmem_mini 自定义打包格式，需逆向提取 |

> 说明：专辑 001-036 中，006/008/013/025 为方法/工具类文章（加载无签名驱动、lsass dump、SysWhispers4、租号器分析），无独立驱动样本。
