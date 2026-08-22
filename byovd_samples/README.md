# BYOVD 样本清单（三篇技术文章对应驱动）

> 收集日期：2026-08-22
> 来源文章：BYOVD 技术文章合集
> 用途：授权环境安全研究 / 逆向验证（严禁无授权使用）

| 文件 | 大小 | SHA256 | 与文章比对 | 来源 |
|------|------|--------|-----------|------|
| mtxC9CB.sys | 20,744 B | `0414c0d5bb6ddbcc84b3d59ce411acf1ed8b17d17054c6192e0a7594b5146d60` | ✅ 一致 |  `drivers/mtxC9CB.sys` |
| LECOMAx.SYS | 18,192 B | `0f2dff4116a84241d8cafe534b63454fb4ea26272da8977be03670701ec6631c` | ✅ 一致 | 同上 `drivers/LECOMAx.SYS` |
| RootLaser.sys | 43,192 B | `85b69f4e518c66b8ba7154ecb1ac1e8791dfe2fdf1e20b7c3a707f59639ac10d` | ✅ 一致 |  |

## 背景情报
- **mtxC9CB.sys**：原名 `MtxVxd.sys`（Matrox Graphics 显卡驱动，2013-05-17 构建），设备 `\\.\DosMtxVxd`，IOCTL Map `0x9C40644C` / Unmap `0x9C406450`，ZwMapViewOfSection 物理内存映射。作者原仓库 `vulnerable-drivers-project/vulnerable-drivers` 已删除（DMCA），现从镜像仓库取得。
- **LECOMAx.SYS**：LECO Corporation「LECO LECOMA Device Driver」（2007-05-09 签名），设备 `\\.\LECOMA64_2`，Map IOCTL `0x80002003u`，MmMapIoSpace+IoAllocateMdl+MmMapLockedPagesSpecifyCache。LOLDrivers 条目 UUID `47d4b71f-eebd-4775-9e7c-b031135e8f1b`（但官方下载为 162KB 另一版本，非此 18KB 样本）。
- **RootLaser.sys**：Adlice Software 签名，设备 `\\.\RootLaser`，多功能 IOCTL（杀进程 `0x22E044` / 强删 `0x22e04c` / 读 `0x22e050` / 写 `0x22e014`），请求魔数 `0xEE00AA77`。配套 LPE exploit 见原仓库。

## 关联本地仓库（含 POC 源码）
- `../UsingBYOVD/`：作者完整 BYOVD 工具集（VS 工程，19 驱动封装，Main.cpp 命令行）
- `../mtxC9CB-Writeup/`：mtxC9CB 逆向报告（README.md + 反汇编 mtxC9CB.sys.c + IDA 库 .i64 + poc.cpp）
- `../RootLaser-LPE/`：RootLaser.sys + exploit.cpp（LPE 提权 POC）
- `../vuln-drivers-ex/`：vulnerable-drivers 合集镜像（87 个驱动，mtxC9CB/LECOMAx 来源）
