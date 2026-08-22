# BYOVD 轻量级读内存驱动“zntport.sys”

---

文件信息

文件设备

zntport

sha256

c653fe66aeb6170899ad8b405b7550e247490a2366bda828bfa3b2a2dc18fa91

0xF10024CCu

Read By 

MmMapIoSpace Map

PDB

```
F:\Products\NTPort\Driver\objfre\amd64\zntport.pdb
```

这个驱动太轻量了

Dispatch Routine 函数

```
NTSTATUS __fastcall sub_10440(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

IOCTL CODE : 0xF10024CC (Read Memory By 

MmMapIoSpace Map

)

有局限性，最多只能读取50个字节

文件已提交至仓库