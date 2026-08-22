# BYOVD 再次分析国产读写内存漏洞驱动"WinHwDriver"

---

这次的读写内存依旧是使用

MmMapIoSpace 的API

设备名称

WinHwDriver

sha256

5b204e0a24b5ea67e79329a8c4eb0513cd52a0e7407b99530323fff4c5b59e34

读内存

0x9C406104

写内存

0x9C40A108

国人这个代码写的，抄袭的艺术成分很高。还有就是很好奇这帮写驱动的人是不知道这么关闭日志输出吗。。。这简直是提供符号逆呀

WinHwDriverDispatch函数

```
NTSTATUS __fastcall sub_1400016B0(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

读内存

读取内存请求结构体数据类型

```
struct _ReadMemoryReq{  ULONG_PTR PhysicalAddress;  // 读取物理地址  ULONG USize;    // 读取颗粒度  ULONG Count;    // 读取颗粒度的份数};
```

看到这种方式真的头皮发麻，想到一个故人---HwRwSys

写内存

写内存请求结构体数据类型

```
struct _WriteMemoryReq{  ULONG_PTR PhysicalAddress;  ULONG USize;  ULONG Count;};
```

依旧循环拷贝

之前的Github仓库已经更名，新地址为
：

这个项目后期会更新更多的BYOVD，以及一些漏洞利用，喜欢的话可以多多的给
星星⭐