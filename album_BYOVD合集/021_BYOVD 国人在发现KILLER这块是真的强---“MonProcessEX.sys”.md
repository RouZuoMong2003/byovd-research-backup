# BYOVD 国人在发现KILLER这块是真的强---“MonProcessEX.sys”

---

这个驱动是由
wwwab123
提交到了

LOLDrivers， 该驱动疑似来源于Ho**r家的安全管家或MagicAnimation

。这个驱动结束进程的部分和之前遥*领先家的基本上算是同宗的了，代码部分几近一样，略有不同，虽然签名很新，但是已经被火绒查杀了...

有用户提供这个问题

文件基本信息

设备链接

MonProcessEX

SHA256

72d0b5615b996cbb01b1ca139e627079094f734da48a0435ffd8480a25d0a258

0x22400Cu

Kill Process

依旧是动态获取函数地址对

IoCreateDeviceSecure

进行了一次包装

虽然需要调用者进程的权限，但是权限限制并不高，相较于之前的

# HWAuidoOs2Ec.sys

有所改进，但是并不高，实在不行换成ALPC吧，有些AV现在比较钟情于minifilter那套通信。

相较于HWAuidoOs2Ec.sys，在处理结束的过程中明显复杂了很多，涉及到了一些策略...

Dispatch函数

```
NTSTATUS __fastcall sub_14000A360(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

结束进程

```
 case 0x22400Cu:        v3 = sub_140003390(Irp);
```

验证了输入长度

通过Pid获取了进程的全路径（利用了动态获取

ZwQueryInformationProcess地址，用这个函数获取了

ProcessImageFileName

）

加入到一些黑名单列表内

最后执行结束进程操作

常规结束进程写法

真心佩服提交了这个驱动的... .. .