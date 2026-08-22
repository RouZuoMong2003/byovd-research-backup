# BYOVD： 来自遥*领先厂家的Killer - "HWAuidoOs2Ec.sys"

---

ESET Research 发布的报告深入剖析了 Gentlemen 勒索软件团伙的“GentleKiller”框架，该工具包旨在禁用 EDR/AV 防护并窃取凭据。研究显示，该组织滥用存在漏洞的合法驱动程序（BYOVD）来彻底致盲安全防御系统。详情请参阅 

ESET Research

。这个驱动文件是其中BYOVD利用驱动之一(报告中提及了Huawei Audio driver，虽然HASH值并未在报告中体现，旧版本文件HASH在列表内)，为什么只单独介绍这个，是因为这个驱动在
文件层面
还未被一些AV厂家拉黑查杀，老版本（sha256:5abe477517f51d81061d2e69a9adebdcda80d36667d0afabe103fda4802d33db）的已经被拉黑.

文件信息

设备名称

HWAudioX64

sha256

90d2e9e994ed8e964845a26dce741ad43b29ff54cf5faa67271d62d4e24acbc8

IOCTL_KILLER_CODE

0x2248DC

符号信息

```
D:\workbuild\audio\source\x64\Release\HWAudioOs2Ec.pdb
```

Killer的本质还是调用了

ZwTerminateProcess结束进程，有点好奇的是有些函数使用了动态获取函数地址，而

ZwTerminateProcess并未使用动态获取函数地址。

这个驱动虽然使用了

IoCreateDeviceSecure创建设备，但是IOCTL 处理部分只有简单的长度验证。

虽然使用了

 L"D:P(A;; GA;;; SY)(A;; GA;;; BA)"，为什么不在

IoCreateDeviceSecure中再加入

FILE_DEVICE_SECURE_OPEN限制限制呢... .. .

有点抽象

Dispatch函数

处理IOCTL CODE部分像“俄罗斯套娃一样”

输入长度验证了长度

驱动利用后期会在仓库

更新