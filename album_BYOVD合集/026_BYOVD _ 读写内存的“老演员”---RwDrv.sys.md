# BYOVD : 读写内存的“老演员”---RwDrv.sys

---

这个驱动来源于软件“

RW-Everything

”,这个驱动虽然签名有点年份，测试了下还能加载。

基本信息

设备名称

RwDrv

sha256

d969845ef6acc8e5d3421a7ce7e244f419989710871313b04148f9b322751e5d

0x222808

MmMapIoSpace 读取内存

0x22280C

MmMapIoSpace 写入内存

0x22282C

Port Out Byte

0x222830

Port In Byte

0x222834

Port Out Word

0x222838

Port In Word

0x22283C

Port Out Dword

0x222840

Port In Dword

Dispatch函数

```
NTSTATUS __fastcall sub_110FC(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

重点关注读写操作

读写使用相同的数据结构

```
typedef struct _MMIO_RW_REQUEST {    PHYSICAL_ADDRESS PhysicalAddress;  // 8 字节，物理地址    ULONG            Length;           // 4 字节，长度（字节数）    ULONG            Type;             // 4 字节，传输类型 0/1/2    PVOID            Buffer;           // 8 字节，用户缓冲区指针} MMIO_RW_REQUEST, *PMMIO_RW_REQUEST;// Buffer : write | read
```

任意读：0x222808

Type 默认2即可

这个Dispatch有点大，如果手动算IOCTL CODE的话，需要拷贝到文本隐藏一些内容，不行就让AI帮忙跑下，验证下即可。

任意写：0x22280C

Type 默认2即可

其他的就不做详细介绍了，任意读写这部分还是受到一部分人喜爱的...