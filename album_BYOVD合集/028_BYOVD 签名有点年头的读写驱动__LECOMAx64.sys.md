# BYOVD 签名有点年头的读写驱动""LECOMAx64.sys

---

签名虽然是

‎2007‎年‎5‎月‎10‎日 3:30:55 测试还是能正常加载的

文件信息

设备名称

LECOMA64_2

sha256

0f2dff4116a84241d8cafe534b63454fb4ea26272da8977be03670701ec6631c

0x80002003u

Map:

MmMapIoSpace + 

IoAllocateMdl + 

MmMapLockedPagesSpecifyCache

使用map方式进行读写，这次的方式有点复杂

MmMapIoSpace+

IoAllocateMdl + 

MmMapLockedPagesSpecifyCache

Dispatch函数

```
NTSTATUS __fastcall sub_116B0(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

输入请求数据结构

```
00000000 typedef struct _INPUT_REQ// sizeof=0x2000000000 {                        00000000     PVOID PhysAddr;00000008     ULONG Mode2;0000000C     ULONG Mode1;00000010     ULONG Size;00000014     ULONG Type;00000018     ULONG Flags;0000001C     ULONG Quota;00000020 }INPUT_REQ, *PINPUT_REQ;
```

应用层请求示例

```
 INPUT_REQ req = { 0 };    req.PhysAddr = phys;    req.Mode1    = 2;    req.Size     = size;    req.Type     = 2;    req.Flags    = 0;    req.Quota    = 2;     PVOID outputBuffer{};          // 映射的地址 BOOL success = DeviceIoControl(        hDevice,        IOCTL_LECOMA_MAP,       // 0x80002003u        &req,                   // 输入缓冲区 (Type3InputBuffer)，长度 0x20        sizeof(INPUT_REQ),             &outputBuffer,          // 输出缓冲区 (UserBuffer)，接收内核传回的 8 字节用户态虚拟地址        sizeof(PVOID),          // 输出长度刚好为 8        &bytesReturned,        NULL    );
```

 

sub_11010把应用层请求的数据结构转化为内部的一个请求数据类型

```
typedef struct _DRV_INTERNAL_REQUEST {    ULONG ConvertedMode;        // 0x00: 由用户态 Mode1 转换而来的内核内部模式状态 (1, 2, 5 或 -1)    ULONG UserRequestSize;      // 0x04: 对应用户态传入的 Size (a2 + 12)    ULONG InternalFlags;        // 0x08: 对应用户态传入的 Type (a2 + 20) -> 驱动核心控制标志！    ULONG Reserved0;            // 0x0C: 64位对齐填充    // 接下来是核心联合体，受偏移 0x08 处的 InternalFlags 严格控制    union {        // =======================================================        // 分支一：当 InternalFlags == 2 时 (您当前测试的物理内存映射分支)        // =======================================================        struct {            unsigned __int64 PhysAddr;           // 0x10 (a3 + 16): 用户传入的完整 64 位物理地址            void*            Mdl;                // 0x18 (a3 + 24): IoAllocateMdl 分配的 MDL 指针            void*            UserVirtualAddr;    // 0x20 (a3 + 32): 映射到用户态的虚拟地址 (最终返回给用户)            void*            KernelVirtualAddr;  // 0x28 (a3 + 40): MmMapIoSpace 返回的内核虚拟地址            ULONG            MapSize;            // 0x30 (a3 + 48): 真正的映射长度 (对应用户态的 req.Flags, 偏移 0x18)            ULONG            CacheCtrlFlags;     // 0x34 (a3 + 52): 缓存控制标志 (对应用户态的 req.Quota, 偏移 0x1C)        } ModeDmaMap;        // =======================================================        // 分支二：当 InternalFlags == 1 时 (设备指令控制分支)        // =======================================================        struct {            char             ReservedBuffer[80]; // 0x10 ~ 0x5F 留空            unsigned __int64 ExtQuota64;         // 0x60 (a3 + 96): 64位扩展配额数据            unsigned char    PhysAddrLowByte;    // 0x68 (a3 + 104): 物理地址的最低1字节        } ModeCommand;        // =======================================================        // 分支三：当 InternalFlags 为其他值时 (简易低字读写分支)        // =======================================================        struct {            unsigned short   ShortAddr;          // 0x10 (a3 + 16): 物理地址的低 2 字节            unsigned short   ShortType;          // 0x12 (a3 + 18): 对应用户态 req.Flags 的低 2 字节        } ModeSimple;    } u;} DRV_INTERNAL_REQUEST, *PDRV_INTERNAL_REQUEST;
```

这个结构是辅助分析...

简单的说就是
outputBuffer
就是返回的映射地址即可

映射的具体实现是在

sub_11520中实现的

申请Pool内存的方式保存了局部变量中的数据

PDRV_INTERNAL_REQUEST我们需要调用

sub_11420完成映射

内部实现有点复杂了...