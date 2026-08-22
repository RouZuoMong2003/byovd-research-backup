# BYOVD Killer---"DCRCVDrv.sys"

---

[信息来源]
：

LOLDrivers issues:403

[文件来源]
：卡饭论坛

文件信息（
疑似
来源于一个安全产品的驱动文件，被违规利用了...）

设备名称

DCRCVDRV_U

SHA256

87e8d39db624f37d3e77aedf487a2dfd197f71a4730ea74f4e7a4341deaec2ff

Killer Code

0x2205C0u

分析核心重点还是放在了Terminate Process上,所以其他的IOCTL CODE有没有可利用点这里就先不做分析了...

使用

IoCreateDevice创建的设备，无权限限制...

这里处理的还是有点多的

定位到

IRP_MJ_DEVICE_CONTROL函数的处理

```
__int64 __fastcall sub_1403C(_DEVICE_OBJECT *DeviceObject, IRP *Irp, __int64 a3)
```

IOCTL CODE多的话，这IDA的F5效果就不是很好了...

找张BinaryNinja的图对比下，优势还是比较明显的

执行结束进程这块，常规操作：

ZwOpenProcess + 

PsLookupProcessByProcessId + 

ObOpenObjectByPointer + 

ZwTerminateProcess ... 

文件已经提交到仓库

RawDriverFiles文件夹内