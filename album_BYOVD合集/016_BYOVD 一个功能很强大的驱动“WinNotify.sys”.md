# BYOVD 一个功能很强大的驱动“WinNotify.sys”

---

 Windows 内核驱动 

WinNotify.sys

 中的本地权限提升（LPE）漏洞。该驱动拥有有效的 Microsoft Authenticode 签名，但没有可识别的厂商信息。

从文件的符号可以看出是一个具备强大读写功能的驱动。

```
F:\Source Codes\Aspect-Driver-Rewrite\x64\Release\Windows-Memory-Informer.pdb
```

攻击者可以绕过 KASLR、读取内核数据结构、窃取 SYSTEM 进程 Token，和传统的内存读写等操作。并在几秒内提升到完整的 

NT AUTHORITY\SYSTEM

 权限。

设备名称

WinNotify

SHA256

4dc3a03a046c210a7c6cd37db8d6bd34bf3760a612232cc82acf941a9e508e0f

0x22200C

获取驱动模块基址

0x222040

内核读取（直接拷贝）

0x222044

内核写入

（直接拷贝）

0x222000

使用

MmCopyMemory读取指定虚拟内存地址数据

0x222004

使用

MmMapIoSpaceEx写入指定虚拟内存地址数据

Dispatch函数

```
NTSTATUS __fastcall sub_140001A10(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

获取驱动模块基址

虽然可以应用API获取，但是这个驱动提供了使用NtQuerySystemInformation 获取的方式。

内核读取

这部分的请求数据结构为

```
typedef struct _KERNEL_READ_INPUT {    ULONG64 Base;      // +0x00  内核基地址（Kernel VA）    ULONG64 Offset;    // +0x08  偏移量（通常填 0）    // 以下是输出区域（驱动会写回同一缓冲区）    ULONG64 Out1;      // +0x10  *(Base + Offset + 0x00)    ULONG64 Out2;      // +0x18  *(Base + Offset + 0x08)    ULONG64 Out3;      // +0x20  *(Base + Offset + 0x10)   ← 关键：必须非0，否则不写入    ULONG64 Out4;      // +0x28  *(Base + Offset + 0x18)    ULONG64 Out5;      // +0x30  *(Base + Offset + 0x20)} KERNEL_READ_INPUT, *PKERNEL_READ_INPUT;
```

为什么会有两套读写呢？因为上面的两种方式比较快，直接拷贝

内核写入

请求数据结构

```
typedef struct _KERNEL_WRITE_INPUT {    ULONG64 Src;   // +0x00  用户态源缓冲区指针（要写入的数据）    ULONG64 Size;  // +0x08  要写入的字节数    ULONG64 Dst;   // +0x10  目标内核地址（Kernel VA，要写入的位置）} KERNEL_WRITE_INPUT, *PKERNEL_WRITE_INPUT;
```

使用MmCopyMemory读取指定虚拟内存地址数据

使用这个方式需要填入CR3页目录基址

请求数据类型

```
struct _INPUT_BUFFER{  ULONG Flags;  ULONG Reversed;  ULONG_PTR VirtualAddress;  ULONG_PTR OutBuffer;  ULONG_PTR Size;  ULONG_PTR DirBase;};
```

这个API就不多做介绍了因为之前Windows defender的一个驱动也是这个API的问题。

这个函数的内部是做了虚拟地址转化为物理地址操作的

va2pa 页表转换

读取数据

很标准化的流程

使用

MmMapIoSpaceEx写入指定虚拟内存地址数据

请求数据结构

```
typedef struct _DIRBASE_WRITE_INPUT {    ULONG     Flags;          // +0x00  标志（通常设为 0）    ULONG64   VirtualAddress; // +0x08  要写入的目标虚拟地址（使用提供的 DirBase 解析）    ULONG64   UserBuffer;     // +0x10  用户态缓冲区指针（写入的数据来源）    ULONG64   Size;           // +0x18  要写入的字节数    ULONG64   DirBase;        // +0x20  CR3 值（PML4 物理地址）} DIRBASE_WRITE_INPUT, *PDIRBASE_WRITE_INPUT;
```

目前代码还未更新到仓库，后期更新到仓库

