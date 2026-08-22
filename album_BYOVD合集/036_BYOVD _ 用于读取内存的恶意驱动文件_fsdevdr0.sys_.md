# BYOVD : 用于读取内存的恶意驱动文件"fsdevdr0.sys"

---

这个驱动的SpcSpOpusInfo为 Autel Intelligent Technology Corp., Ltd.（这个搜索下就知道哪家了，不知道是不是他家的驱动签名泄露了，搞了一堆恶意驱动出来）和之前的利用MmCopyVirtualMemory函数的那个驱动是同源的...

设备符号链接：

DR0

文件SHA256:

82c099187a84c90716971a515a8e3049029f14da50caebbdbfca010bf21ce9be

这次驱动名称以符号链接命名了

PDB路径

```
C:\Users\k\Downloads\WinPmem-4.0.rc1\WinPmem-4.0.rc1\kernel\x64\Release\fsdevdr0.pdb
```

这个驱动还是需要点特权才能创建设备，毕竟使用了

IoCreateDeviceSecure函数

读取操作采用了两套：默认的IRP  还有一个是FAST IO的方式

IRP_MJ_READ：

sub_14000A510

DriverObject->FastIoDispatch->FastIoRead ： 

sub_14000A680

IRP_MJ_DEVICE_CONTROL ： 

sub_1400012E0

IOCTL CODE : 

0x22C80Fu
 获取一些数据（SYSTEM CR3 、

NtBuildNumber、KernelBase 、

PhysicalRangeCount和

PhysicalRanges

）

+0xA30 : PhysicalRangeCount

+0xA38 : PhysicalRanges

获取内核基址

IOCTL CODE:

0x22C807u
 设置读取的方式（4（

MmMapIoSpace Read 

）、5(

ZwMapViewOfSection Read 

)、6(Direct Copy Read)），读的时候会用到

IRP READ和FAST IO READ底层读取的函数是一样的，只不过并不像之前很多驱动是通过IOCTL CODE进行
读
(
写
)操作的，

IRP_MJ_READ（

sub_14000A510

）

在读取之前一定要通过控制码

0x22C807u设置相应的读取方式

三种读取独立读取内存的方式，4（MmMapIoSpace）5（ZwMapViewOfSection） 6（Direct Copy）。

FAST IO READ 依旧是这三个

。
