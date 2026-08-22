# BYOVD 来自国内制造大厂的内存写驱动“WinMsrDev”

---

WinMsrDev驱动来自国内电脑制造大厂*想的驱动，这个厂家的BYOVD数量着实有点多，虽然这个驱动已经被申请了CVE编号（

CVE-2025-8061

），但是在Windows11的机器上测试依旧可以加载成功的。

原始文件名称

LnvMSRIO.sys（我一般以设备名称为准）

设备名称

WinMsrDev

0x9C40A108

Write Physical Memory 

0x9C406104

Read Physical Memory 

0x9C402084

0x9C402088

Read Msr

Write Msr

Dispatch函数地址

```
NTSTATUS __fastcall sub_140001580(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

读物理内存

读取物理内存请求数据结构

```
00000000 struct _READ_PHYSICAL_MEMORY // sizeof=0x1000000000 {                                       // XREF: READ_PHYSICAL_MEMORY/r00000000     ULONGLONG PhysicalAddress;00000008     ULONG CopyType;0000000C     ULONG ReadCount;00000010 };<br  />00000010 typedef struct _READ_PHYSICAL_MEMORY READ_PHYSICAL_MEMORY;<br  />00000008 typedef struct _READ_PHYSICAL_MEMORY *PREAD_PHYSICAL_MEMORY;
```

这个读取太抽象了，比写还抽象（这拷贝方向有点反人类）

写物理内存

写请求数据结构

```
<br  />typedef struct _WRITE_PHYSICAL_MEMORY{  ULONGLONG PhysicalAddress;  ULONG CopyType;  ULONG WriteCount;  BYTE Data[1];}WRITE_PHYSICAL_MEMORY, *PWRITE_PHYSICAL_MEMORY;
```

不晓得这帮人写驱动的习惯，为什么这么喜欢这种拷贝方式，之前分析的一些驱动也是这样带拷贝颗粒对齐度的。

--

由于读写，他们用了习惯上的
拷贝粒度
，为了编写代码方便拷贝粒度字段
CopyType设置为1
即可，这样读写
Count
即是习惯上的读写长度（这里也不计较那点拷贝效率了）。

读msr

写msr

目前代码还未更新到仓库，后期更新到仓库

最近修改了代码的部分框架，已经fork的需要更新下
