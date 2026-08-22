# BYOVD 读写有些鸡肋的驱动“MyPortIO_x64.sys”

---

驱动来自

AsrPolychromeRGBSetup(v2.0.217).exe 安装程序.

MyPortIO_x64.sys

 是一个典型的 

BYOVD（Bring Your Own Vulnerable Driver）

 驱动，主要用于本地权限提升（Local Privilege Escalation）和任意物理内存读写。

基本信息

厂商

：Nuvoton Technology Corporation（新唐科技）

常见来源

：随 ASRock Polychrome RGB（或部分主板 RGB 控制软件）一起分发

功能

：端口 I/O（Port I/O）和物理内存映射访问

签名

：合法的微软签名（或 EV 证书），可正常通过 Driver Signature Enforcement（DSE）

设备链接

MyPortIODev

sha256

18bf6cf0224a41058ba3944ff0df9e12fa256c7c353d6fa6132a464cd5db5709

0x9C406680

只能读取4个字节数据

0x9C40A684

只能写入4个字节数据

驱动文件版本号：2.0.2008.128

Dispatch 函数

```
NTSTATUS __fastcall sub_140002020(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

读取4字节

这个IOCTL CODE对应默认 3

输入数据的长度必须是 12 个字节长度

```
typedef struct _READ_MAP_REQ {    PHYSICAL_ADDRESS PhysicalAddress;  // 0x00    ULONG            MapSize;          // 0x08  ← 要映射多少字节（无实际意义，仅用于 MmMapIoSpace）}READ_MAP_REQ;
```

MapSize 默认4即可，因为也只能读取前4个字节的数据，太鸡肋了...

写入4字节

请求数据长度验证

这个IOCTL CODE 对应默认 3，请求长度不能小于12

请求数据结构

```
typedef struct _WRITE_MAP_REQ {    PHYSICAL_ADDRESS PhysicalAddress;  // 0x00    ULONG            MapSize;          // 0x08  ← 要映射多少字节（无实际意义，仅用于 MmMapIoSpace）    ULONG            WriteValue;       // 0x0C  ← 真正要写入的 4 字节数据} WRITE_MAP_REQ;
```

鸡肋的是map的长度并不影响要写入的数据长度，因为只能写入前4个字节的数据。

食之无味弃之可惜，kdmapper集成了这个驱动的利用。

可以用作物理内存的任意读写使用... .. .

驱动利用后期会在仓库

更新。