# BYOVD 来自“巨硬”老版本杀软驱动的Killer "KSLDriver.sys"

---

这个驱动文件和之前分析的可以下载到符号的"KSLD"疑似是同源的，这个驱动的一些基本信息

设备名称

通过注册表获取（你自定义即可）

sha256

d5764d24e78914ab2a9db6b24e323342d0b37998f43add1a9e49b00992b0d645

0x222044

subcmd:8  Kill process

文件版本

1.1.0013.0

Product

Microsoft Malware Protection

Copyright

© Microsoft Corporation. All rights reserved.

Original Name

KSLDriver.sys

Date signed

2011-09-16 22:28:00 UTC

通过注册表获取设备名称，所以想要利用的话需要先行的写注册表

结合

创建设备和符号链接字符串

创建设备由动态获取

IoCreateDeviceSecure
函数地址，结合

D:P(A;;GA;;;SY)(A;;GA;;;BA)

实现创建设备，对进程创建设备有权限限制

注册表还需要设置

为这部分是执行了验证操作的

获取相应的注册表信息

AllowedProcessName
和

ImagePath

可以参考

进行设置

```
\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\KslD（必须替换为你自定义的设备链接名称）注意AllowedProcessName 进程路径的格式
```

在处理IRP_MJ_CREATE （

sub_115D0 ： 

IRP_MJ_CLEANUP 和

IRP_MJ_CREATE 

）的时候

在这里获取了进程的NT全路径，并与之前获取的注册表

AllowedProcessName
信息： 

(PCUNICODE_STRING)Dst + 5进行了校验

Disapatch 函数

```
NTSTATUS __fastcall sub_11750(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

IOCTL CODE ： 

0x222044

请求的数据结构为：

```
00000000 struct _INPUT_REQ // sizeof=0x800000000 {                                       // XREF: INPUT_REQ/r00000000     DWORD SubCmd;00000004     DWORD Value;  // Pid00000008 };
```

获取进程对象

验证

结束进程

参考文章：《Born to Defend, Weaponized to Kill: Weaponizing Microsoft’s Own Driver to Kill EDRs》