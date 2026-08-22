# BYOVD 新加国产读写内存利器

---

仅作为学习使用，严禁违法使用，特此声明

这次这个BYOVD是一个国产的驱动，看到很多人称之为
chinese_cheat_driver.sys
，我一般会根据设备名称作为驱动的名称，所以这个驱动在这篇文章被称作：“
facebook-media
”（名字很奇怪）

驱动名称

facebook-media

sha256

4f412f9aa89994cda45422d23d6d961809225de9a4f5a8bfbfb9ac0e8725917e

这个驱动的设备名称是相对加密（静态加密了，不亏是出自国人之手）

不过不用担心，使用传统的工具加载驱动之后使用winobj等工具搜索下就可以获取到设备名称

驱动功能：

0x222018

Physical Memory Read

0x22201C

Physical Memory Write

0x222000

Virtual

Memory Read

这里的读主要采用的是之前没有介绍的函数

MmCopyMemory

```
NTSTATUS MmCopyMemory( [in] PVOID TargetAddress, [in] MM_COPY_ADDRESS SourceAddress, [in] SIZE_T NumberOfBytes, [in] ULONG Flags, [out] PSIZE_T NumberOfBytesTransferred);
```

虚拟内存读和物理内存读主要的核心函数都是sub_140002160

区别就是虚拟内存多了一个va2pa的操作

```
sub_1400021F0(VirtualAddress, VirMemReadReq->DirBase);// VA2PA
```

我们现在详细介绍下虚拟内存读

处理交互的函数为：sub_140001560

处理虚拟内存读的函数为：

应用层的请求数据类型为

```
00000000 struct _VirtualReadReq // sizeof=0x2800000000 { // XREF: VirtualReadReq/r00000000 ULONG_PTR Reversed;00000008 ULONG_PTR VirtualAddress;00000010 ULONG_PTR ReadBuffer;00000018 ULONG_PTR Size;00000020 ULONG_PTR DirBase;00000028 };
```

下面这个函数主要用于地址转换的

物理内存读的话就不需要这个函数转化了

物理内存的请求读数据类型为

```
00000000 struct _PAReadReq // sizeof=0x2000000000 { // XREF: PAReadReq/r00000000 ULONG_PTR Resersed;00000008 ULONG_PTR PhysicalAddress;00000010 ULONG_PTR ReadBuffer;00000018 ULONG_PTR Size; };<br  />00000020 typedef struct _PAReadReq PAReadReq;
```

物理内存写主要依靠的函数是之前介绍过的

MmMapIoSpaceEx 配合 MmUnmapIoSpace

```
PVOID MmMapIoSpaceEx( [in] PHYSICAL_ADDRESS PhysicalAddress, [in] SIZE_T NumberOfBytes, [in] ULONG Protect);
```

由于物理内存读写没有提供相应的va2pa的操作，可以配合之前那篇文章“

这个新驱动的利用目前还没有更新到原项目：

中，近期会及时的更新的

喜欢这个项目的 还请多多给星星⭐支持下该项目