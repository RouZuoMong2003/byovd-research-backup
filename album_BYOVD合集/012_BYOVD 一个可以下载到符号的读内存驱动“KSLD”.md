# BYOVD 一个可以下载到符号的读内存驱动“KSLD”

---

这次的读驱动利用的API和之前文章介绍的不同，这次利用的是：MmCopyMemory

```
NTSTATUS MmCopyMemory(  [in]  PVOID           TargetAddress,  [in]  MM_COPY_ADDRESS SourceAddress,  [in]  SIZE_T          NumberOfBytes,  [in]  ULONG           Flags,  [out] PSIZE_T         NumberOfBytesTransferred);
```

这个驱动是WDF类型的，好消息是可以从微软下载到pdb符号文件，坏消息是分析起来
贼麻烦
... 

设备名称

KSLD

sha256

224fec726efabd577f58573dee38da401c5caa316725afd5f6db3d81cddc9686

IOCTL

0x222044

SubCmd

12

提前把应用层请求数据类型放出来：

```
#pragma pack(push, 1)struct IoReadInput {    unsigned int sub_cmd;    unsigned int reserved;    unsigned __int64 address;  // 和mode配套    unsigned __int64 size;    unsigned int mode;        // 1 : 物理地址  2：虚拟地址    unsigned int padding;};#pragma pack(pop)
```

由于wdf的驱动和wdm驱动在创建设备区别还是很大的，由于文件太大，我们需要通过

DeviceControl快速定位

真正处理请求的是

调用了底层处理函数

CCommand::Handle

```
//CDeviceKsl::OpDeviceControl 中 21行是怎么得到的？//CDeviceKsl::Initialize 212行左右 // v23 = CCommand::Initialize(Memory);
```

CCommand::Handle 是如何从

```
(*(__int64 (__fastcall **)(__int64, _QWORD, void *, unsigned __int64, void *, unsigned __int64 *, _QWORD))(*(_QWORD *)pCCommandInstance + 16i64))
```

得到的呢？虚表就是很烦...定位到

CCommand

x交叉引用

双击第一个

第三个对应的就是

CCommand::Handle 函数

```
NTSTATUS __fastcall CCommand::Handle(        CCommand *this,        __int64 SubCommandId,        IoReadInput *InputBuffer,        unsigned __int64 InputBufferLength,        void *OutputBuffer,        unsigned __int64 *OutputBufferLength)
```

MmCopyMemory地址

这个地址是对象初始化的时候动态获取的

这个驱动，是目前分析的比较繁琐的驱动。

目前代码还未更新到仓库，后期更新到仓库

驱动文件和分析的ida文件也会同步上去，更新后会在留言中回复