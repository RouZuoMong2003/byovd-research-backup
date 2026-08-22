# BYOVD 读写驱动“HP_SWTOOLS_DRIVER.sys”

---

【
驱动来源
】这个驱动来源于10fax01在

LOLDrivers提交的issues:401

文件信息

设备链接

HP_WKS_SWTOOLS_DRIVER

sha256

bf07c46effde8b6b0fd3c9586a5a9636800fb37418c1e8e606c67cb613cbf832

0x9C40A110u

Write Physical Address Memory By 

MmMapIoSpace

0x9C40610Cu

Read Physical Address By MmMapIoSpace

0x9C406104u

Map(

MmMapIoSpace + 

IoAllocateMdl +

MmMapLockedPagesSpecifyCache

 

)

0x9C40A108u

UnMap

优先使用0x9C40A110u + 0x9C40610Cu完成读写内存...

0x9C40610C 读物理内存操作

读请求数据结构

```
00000000 #pragma pack(push, 1)00000000 struct _READ_REQ // sizeof=0xC00000000 {                                       // XREF: READ_REQ/r00000000     PVOID PhysicalAddress;00000008     ULONG Size;0000000C };0000000C #pragma pack(pop)
```

需要注意要么使用这个
数据结构必须1字节对齐
，要么使用数组请求，输入长度是12个字节（做了校验处理）

0x9C40A110 写物理内存操作

写入的请求数据结构（
数据也需要1字节对齐，输入长度有校验
）

```
#pragma pack(push, 1)typedef struct _WRITE_MEM_REQ{    PHYSICAL_ADDRESS PhysicalAddress;    ULONG            Size;    PVOID            BufferAddress;    ULONG            MaxSize;} WRITE_MEM_REQ, *PWRITE_MEM_REQ;#pragma pack(pop)<br  />
```

0x9C406104 Map

MmMapIoSpace + 

IoAllocateMdl + 

MmBuildMdlForNonPagedPool

+ 

MmMapLockedPagesSpecifyCache 进行映射

这个请求结构和read的请求结构是一样的，但是返回的数据结构需要注意（这个在UnMap的时候会用到）

Map的数据结构

```
typedef struct _MAP_OUTPUT_RES{    PVOID KernelAddress;    PVOID UserAddress;    PMDL  Mdl;    SIZE_T Size;} MAP_OUTPUT_RES, *PMAP_OUTPUT_RES;<br  />
```

0x9C40A108 UnMap

这部分的数据结构就是Map时候OutputBuffer对应的数据类型

由于有了读写的请求IOCTL CODE 这里就不多做分析了

这个驱动的利用，暂时还未同步到代码仓库：

后期会及时同步至该仓库