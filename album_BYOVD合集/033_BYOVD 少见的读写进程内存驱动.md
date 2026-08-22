# BYOVD 少见的读写进程内存驱动

---

文件信息

设备名称

KKYUM

sha256

72bd55f4459c992b9caa1a33cb6862f1f3085ca35839c58dee8b75db22ca605f

0x22265Cu

Read Process Memory

0x222658u

Write Process Memory

这里所谓实现进程内存的读写操作是因为使用

MmCopyVirtualMemory
这个API实现的，当然这个API也不是无敌的存在......

Dispatch Routine函数

```
NTSTATUS __fastcall sub_1400015C0(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

0x22265Cu : Read Process Memory

请求数据结构

```
// 单个内存读取请求条目，大小为 24 字节typedef struct _MEMORY_READ_ENTRY {    PVOID64 SourceAddress;  // &v58[6 * k]     -> 偏移 0 字节 (8字节指针)    PVOID64 TargetAddress;  // &v58[6 * k + 2] -> 偏移 8 字节 (8字节指针)    ULONG_PTR BufferSize;   // &v58[6 * k + 4] -> 偏移 16 字节 (8字节无符号整数)} MEMORY_READ_ENTRY, *PMEMORY_READ_ENTRY;// 完整的输入缓冲区结构，头部占 8 字节typedef struct _DRIVER_INPUT_BUFFER {    ULONG TargetPid;        // 偏移 0 字节 (4字节)    ULONG EntryCount;       // 偏移 4 字节 (4字节)    // 后面紧跟结构体数组，由于 8 字节对齐，此处不需要额外 Padding    MEMORY_READ_ENTRY Entries[1]; } DRIVER_INPUT_BUFFER, *PDRIVER_INPUT_BUFFER;
```

还是吐槽下IDA计算IOCTL CODE 不如BinaryNinja那么效率

0x222658u : Write process memory

请求数据类型

```
// 单个内存写入请求条目（共 24 字节）typedef struct _MEMORY_WRITE_ENTRY {    PVOID64 TargetAddress;  // &v65[6 * k]     -> 目标进程的虚拟内存接收地址 (8字节)    PVOID64 SourceAddress;  // &v65[6 * k + 2] -> 当前进程的本地数据源缓冲区 (8字节)    ULONG_PTR BufferSize;   // &v65[6 * k + 4] -> 准备写入的内存大小 (8字节)} MEMORY_WRITE_ENTRY, *PMEMORY_WRITE_ENTRY;// 完整的写入缓冲区结构（头部占 8 字节）typedef struct _DRIVER_WRITE_INPUT_BUFFER {    ULONG TargetPid;        // 偏移 0 字节 -> 目标进程 PID (4字节)    ULONG EntryCount;       // 偏移 4 字节 -> 后面跟着的写入请求条目数量 (4字节)<br  />    // 动态请求条目数组 (大小为 EntryCount * 24 字节)    MEMORY_WRITE_ENTRY Entries[1]; } DRIVER_WRITE_INPUT_BUFFER, *PDRIVER_WRITE_INPUT_BUFFER;
```

文件已提交至仓库：

)
 和LOLDrivers
