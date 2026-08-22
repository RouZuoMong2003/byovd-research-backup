# BYOVD 已经被利用的读写驱动“ktapi.sys”

---

ktapi.sys是由德国工业自动化及嵌入式计算机厂商 

Kontron（控创）

 开发的 64 位内核模式驱动程序。该驱动原本用于合法用途（例如管理 RAID 阵列和读取存储设备的 S.M.A.R.T. 数据），但在 2026 年中被安全研究人员[
Marcus Hutchins
]"
Not very gentlemanly: Analyzing a zero-day exploit used by The Gentlemen ransomware to disable targets’ EDRs
"发现正被勒索软件组织用作 

BYOVD（自带漏洞驱动程序）

 攻击的核心武器，刚得到的热乎的驱动文件。

文件信息

设备名称

ktapi

sha256

7ee17efef04bb7c9de90d5210263ed6993f867e5a11f86e65e3bb1362c7de237

0x82007000u

ZwMapViewOfSection  Map Memory

0x82007100u

ZwUnmapViewOfSection UnMap Memory

 

虽然签名有点年头，但是在Windows11上依旧可以成功加载

派遣函数

```
NTSTATUS __fastcall sub_112FC(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

使用

ZwMapViewOfSection映射内存

映射的数据结构

```
typedef struct _PHYSICAL_MAP_COMMAND {    union {        // 输入时的数据结构        struct {            ULONG InterfaceType;          // Offset 0x00 (4 字节) - 对应 INTERFACE_TYPE            ULONG BusNumber;              // Offset 0x04 (4 字节) - 总线号            LARGE_INTEGER PhysicalAddress;// Offset 0x08 (8 字节) - 要映射的物理地址            ULONG AddressSpace;           // Offset 0x10 (4 字节) - 0:内存, 1:I/O            ULONG Length;                 // Offset 0x14 (4 字节) - 映射的长度        } Input;                          // 总计 24 字节 (0x18)<br  />        // 输出时的数据结构        struct {            PVOID MappedVirtualAddress;   // Offset 0x00 (8 字节) - 映射成功的虚拟地址指针        } Output;    };} PHYSICAL_MAP_COMMAND, *PPHYSICAL_MAP_COMMAND;
```

需要一定设置的字段

```
// PhysicalAddress 和 Length
```

ZwUnmapViewOfSection

把之前映射的地址填入即可

目前代码已经同步至仓库

仓库中使用这种方式进行映射的读写驱动还有CorMem，目前代码除了请求数据结构不同，基本框架和CorMem是几近相同的。

这个驱动的其他版本HASH

89ba754861e11d9db4440b2b5db61fd5bee16752e4623c4271b8fdd0a666c677

9ca9432b0d29204cb5420a1a6b01533d4552130c2a8a5ecd7837efadefb4a046