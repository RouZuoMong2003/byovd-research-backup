# BYOVD 依旧是个可以Map Memory的驱动

---

驱动来源于旧版本的GPU-Z，驱动文件名称

GPU-Z-v8.sys，很少会有正经的软件在TMP目录下创建驱动的

，下面是VT上的一些信息

这个版本已经被

Elastic Security
定义的

Windows_VulnDriver_GPUZ 
yara规则匹配，

新版本已经全绿了（
新版本：

GPU-Z-v8.sys

 

sha256

:

999cf056a298cfce5f5a61d44c218ffafccd36ecff53e433768512073e6bf005

）。

可以分析研究玩玩，目前在Windows11上还是可以正常加载的（还未被Windows自身拉黑），可以熟悉下这类读写的大致操作...

文件信息

设备链接符号

和驱动名字保持一致即可

SHA256

beb24158f3c09443c70109380c4cffebfe446b9c462a0de949dc6f93345b0f63

0x8000645Cu

Map (

MmMapIoSpace +

IoAllocateMdl + 

MmBuildMdlForNonPagedPool + 

MmMapLockedPagesSpecifyCache

)

Dispatch Routine 函数

```
NTSTATUS __fastcall sub_140001EF0(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

Map 的方式由MmMapIoSpace +

IoAllocateMdl + 

MmBuildMdlForNonPagedPool+ 

MmMapLockedPagesSpecifyCache 组合的方式进行映射

验证了输入请求数据的长度，所以请求数据类型建议如下所示，当然也可以直接使用12个的数组...

```
00000000 #pragma pack(push, 1)00000000 struct _MAP_REQ // sizeof=0xC00000000 {                                       // XREF: MAP_REQ/r00000000     PVOID PhysicalAddress;00000008     ULONG MapSize;0000000C };0000000C #pragma pack(pop)<br  />0000000C typedef struct _MAP_REQ MAP_REQ;<br  />00000008 typedef struct _MAP_REQ *PMAP_REQ;
```

使用MAP进行读写，也算是这个BYOVD里读写类型的老"演员"了...