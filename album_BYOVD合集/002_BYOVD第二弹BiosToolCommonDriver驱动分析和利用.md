# BYOVD第二弹BiosToolCommonDriver驱动分析和利用

---

BiosToolCommonDriver
(

SHA256: 177227f68cc28ee7726381b95f7d2215da35be3750157ebcb7e113201059026c) 

和CorMem不同的利用点是这个驱动
读写内存
利用的函数是

MmMapIoSpace(相较而言比较稳定)

```
<br  />
```

自带读写内存和内存转换功能

```
static constexpr ULONG IOCTL_READ_PHYSICAL	= 0x22202Cu;static constexpr ULONG IOCTL_WRITE_PHYSICAL	= 0x222030u;static constexpr ULONG IOCTL_VIRTUAL2PHYSICAL	= 0x222034u;
```

```
PVOID MmMapIoSpace(  [in] PHYSICAL_ADDRESS    PhysicalAddress,  [in] SIZE_T              NumberOfBytes,  [in] MEMORY_CACHING_TYPE CacheType);
```

使用
IDA
分析下，快速定位Dispatch函数(

140001390

)

和Cormem一样有个好处是IOCTL 具有VirtualMemory to PhysicalMemory的功能。

写内存（

1400031A0

）
还相对正常点：

读内存（

140002708

）
真的是有点畸形的写法

以上代码均在github仓库（
https

:

//
）

虚拟地址转换(

140002DA8

)

还是老生常谈的那句话，不是所有的BYOVD都像这个驱动和cormem是提供相应的虚拟地址转换成物理地址的操作，如果想要打造自己的“武器库”，需要用其他的手段是实现这个转换函数。

效果展示：

提权操作

把进程提升了PPL（

Protected Process Light

），目前以自身进程为例展示

提醒下（即使你提升为PPL，你也阻挡不了驱动级别的结束（使用ZwTerminateProcess， 这就是为什么带有这个函数的能在应用层调用执行的就可以结束一些杀软等进程））后续会继续更新github的代码仓库，希望大家喜欢的话可以关注和给github仓库一些小星星⭐

```

```