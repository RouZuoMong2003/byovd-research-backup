# 利用BYOVD打造属于你自己的"武器库"

---

技术解析：以 CorMem.sys

 为例看 BYOVD 攻击演练

在现代 Windows 安全防御体系中，内核层的保护（如 DSE 驱动签名强制保护、PatchGuard）使得黑客直接加载未经签名的恶意驱动变得几乎不可能。然而，攻击者通过一种名为 

BYOVD（Bring Your Own Vulnerable Driver，自带脆弱驱动）

 的技术成功绕过了这一限制。

BYOVD/UsingBYOVD

 恰恰是这一攻击范式的典型武器化实现。

BYOVD 攻击的核心思想是："
借尸还魂
"

。

攻击者在获得系统的管理员权限（但还不是内核或系统级权限）后，不加载恶意驱动，而是主动在目标机器上安装一个

完全合法、带有微软有效数字签名、但自身存在安全漏洞

的第三方商业驱动。随后，攻击者通过应用层程序向该驱动发送特定的控制请求，强迫该驱动利用其合法的内核权限去执行攻击者指定的恶意操作（如任意内存读写、关闭杀毒软件进程等）。

本文利用的驱动为：CorMem.sys(SHA256: 40c855d20d497823716a08a443dc85846233226985ee653770bc3b245cf2ed0f )

漏洞利用方式：读写内存

```
constexpr ULONG IOCTL_MAP  = 0x22200Cu;constexpr ULONG IOCTL_UNMAP  = 0x222010u;constexpr ULONG IOCTL_V2P  = 0x22201Cu;
```

IDA分析

```
NTSTATUS __fastcall sub_140002C5C(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

吐槽下，日志都不隐藏...

读写操作的核心

ZwMapViewOfSection函数的滥用

```
NTSYSAPI NTSTATUS ZwMapViewOfSection(  [in]                HANDLE          SectionHandle,  [in]                HANDLE          ProcessHandle,  [in, out]           PVOID           *BaseAddress,  [in]                ULONG_PTR       ZeroBits,  [in]                SIZE_T          CommitSize,  [in, out, optional] PLARGE_INTEGER  SectionOffset,  [in, out]           PSIZE_T         ViewSize,  [in]                SECTION_INHERIT InheritDisposition,  [in]                ULONG           AllocationType,  [in]                ULONG           Win32Protect);
```

读写操作，简单的演示应用是给进程提权或者提升PPL等操作，当然既然拥有了读写功能，那么在一定范围内也是拥有了一些特殊的操作，如获取一些函数地址进行进程结束，手动映射无签名驱动...

这里简单的展示下提权的效果

具体代码请查看项目，如果喜欢还请关注和点亮⭐

```

```

提醒：驱动自身的虚拟内存转化为物理内存的IOCTL操作在新版本的windows11上存在问题，需要自行研究如何利用...