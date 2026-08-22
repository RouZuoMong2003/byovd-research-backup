# BYOVD 比较少有的强制删除文件的“IMFForceDelete.sys”

---

漏洞 CVE-2019-6494 / CVE-2025-26125，来源于IObit Malware Fighter 的强制删除组件 IMFForceDelete.sys。

设备名称

IMFForceDelete123

SHA256

ef4e4b88df24825dbf4e7131e71a41002715d38b7a8c0c432aa936c854152ef3

0x8016E000u

强制删除文件

Dispatch函数

```
NTSTATUS __fastcall sub_11374(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

只有一个控制码需要处理，专属强删文件

需要的强删文件路径经过处理后保存到了

获取文件句柄

这里使用的

IoCreateFile获取文件句柄，其实还有些强制删除文件不适用这种方式获取。

强制删除的逻辑是通过强行去除/重置文件的所有锁定和特殊属性（如只读、系统、隐藏、或者杀软加的过滤锁）。把文件属性强制刷回 

FILE_ATTRIBUTE_NORMAL

，清除掉阻碍文件被删除的属性屏障，为下一步的真正擦除（可能是另一个发 

IRP_MJ_SET_INFORMATION

 且子功能为 

FileDispositionInformation

 的函数）铺平道路。

在

sub_115FC中主要是修改文件属性的

首先尝试通过文件卷结构体 

VPB

 获取设备。如果失败，会通过 

_bittest

 检查文件对象的标志位（如是否是裸卷设备、临时文件等），最后保底调用 

IoGetRelatedDeviceObject

。

```
// 几个关键的处理部分memset(&FileBasicInformation, 0, sizeof(FileBasicInformation));// 强行去除/重置文件的所有锁定和特殊属性（如只读、系统、隐藏、或者杀软加的过滤锁）FileBasicInformation.FileAttributes = FILE_ATTRIBUTE_NORMAL;// 文件属性强制刷回 FILE_ATTRIBUTE_NORMALIrp->AssociatedIrp.SystemBuffer = &FileBasicInformation;CurrentStackLocation[-1].MajorFunction = IRP_MJ_SET_INFORMATION;// 修改文件CurrentStackLocation[-1].DeviceObject = DeviceObject;v6 = FileObject;CurrentStackLocation[-1].Parameters.SetFile.Length = 40;CurrentStackLocation[-1].FileObject = v6;CurrentStackLocation[-1].Parameters.SetFile.FileInformationClass = FileBasicInformation;CurrentStackLocation[-1].Parameters.SetFile.FileObject = FileObject;
```

修改部分采用了手动构造了IRP 请求包，调用

IofCallDriver直接怼给底层驱动，并等待完成。

函数

sub_117CC执行强制删除

太暴力了... . .

并没有使用传统的直接调用ZwDeleteFile进行删除文件，而是手动构造了IRP 请求包，调用

IofCallDriver直接怼给底层驱动，并调用 KeWaitForSingleObject 等待底层完成。

使用简单，直接传入以"\\??\\"开头的宽字节文件全路径即可。

驱动利用后期会在仓库

更新