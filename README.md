# BYOVD Research Backup

BYOVD（Bring Your Own Vulnerable Driver）内核安全研究资料备份仓库。

## 内容结构

| 路径 | 说明 |
|------|------|
| `album_BYOVD合集/` | 36 篇 BYOVD 技术文章全文（md） |
| `drivers_分类/` | 26 个驱动样本，按功能分类 + 完整清单（SHA256 已核对） |
| `UsingBYOVD/` | BYOVD 工具集源码（VS 工程，驱动封装 + 命令行工具） |
| `vuln-drivers-ex/` | 易受攻击驱动合集（87 个）+ 分析 writeups |
| `byovd_samples/` | 核心驱动样本与来源说明 |
| `mtxC9CB-Writeup/` | 驱动逆向报告 + 反汇编 + IDA 数据库 |
| `RootLaser-LPE/` | RootLaser 驱动 + LPE 利用研究 |
| `byovd_analysis_20260822.md` | 驱动 IOC 与技术分析报告 |
| `byovd_usage_guide_20260822.md` | 驱动加载/调用使用指南 |

## drivers_分类 明细

- `01_内存读写驱动/` — 17 个（物理/内核内存读写，含 mtxC9CB、LECOMAx64、WinRing0、PGRHostControl 等）
- `02_进程终结Killer/` — 7 个（BootRepair、GGProtect64、KSLDriver 等）
- `03_多功能驱动/` — RootLaser（读写 + 杀进程 + 强删）
- `04_文件操作驱动/` — IMFForceDelete（强删任意文件）

## 用途与合规

- 用途：内核安全研究、驱动逆向、防御检测/威胁狩猎（YARA/Sigma/EDR 规则开发）
- 合规：所有样本仅用于授权环境的安全研究与学习，请遵守适用法律法规，勿用于任何非法用途
