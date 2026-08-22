# BYOVD 新增读写内存驱动“PGRHostControl”

---

在新版Windows11上测试无任何问题，并未被ban可以正常加载利用

设备名称

PGRHostControl

SHA256

4b0e9834dd672e4ce81464d8887c71f9a0942140557cd0ad321da9a1aa849959

Mapping

0x80102040

UnMapping

0x80102044

这个驱动的读写是通过

ZwMapViewOfSection 和 

ZwUnmapViewOfSection配合进程读写操作。

请求数据类型

```
struct _MapReq{  PVOID Size;  PVOID PhysicalAddress;  HANDLE Handle;  PVOID MappingAddress;  PVOID SectionObject;};
```

IRP_MJ_DEVICE_CONTROL 函数 

sub_1400016D8

Mapping : 0x80102040

Unmapping:0x80102044

这个驱动和之前的CorMem是使用了同样的API实现的读写内存

所以这部分的读写代码可以参考 

项目中CorMem的代码形式

读内存

写内存

还请多多关注代码仓库：

给星星⭐支持下