# BYOVD 多功能驱动文件"RootLaser.sys"

---

一直忽略了这个小透明驱动，因为原先的POC只给了一个半吊子的结束进程的操作（实际上并不能结束PPL 进程，在当代就显得威力甚微了），昨天看到这个驱动又被别人重新利用了提权至SYSTEM操作，发现具备读写内存的操作，索性多看了几眼IOCTL CODE又发现了强制删除文件...

文件信息

设备链接

RootLaser

SHA256

85b69f4e518c66b8ba7154ecb1ac1e8791dfe2fdf1e20b7c3a707f59639ac10d

SpcSpOpusInfo

Adlice Software

0x22E044u

Kill Non-PPL Process

0x22e04cu

Force Delete File

0x22e050u

Read Kernel Virtual Memory

0x22e014u

Write Max 8 Bytes

使用IoCreateDeviceSecure创建设备，需要注意利用权限。

Dispatch Routine函数

```
NTSTATUS __fastcall sub_140001870(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

IDA这个解析...

Kill Non-protected Process
 ：

0x22E044u

请求数据类型

```
0000008 typedef struct _FILE_REMOVE_REQUEST *PFILE_REMOVE_REQUEST;<br  />00000000 struct _KILL_PROCESS_REQUEST // sizeof=0x800000000 {                                       // XREF: KILL_PROCESS_REQUEST/r00000000     ULONG Magic;00000004     ULONG ProcessId;00000008 };<br  />00000008 typedef struct _KILL_PROCESS_REQUEST KILL_PROCESS_REQUEST;<br  />00000008 typedef struct _KILL_PROCESS_REQUEST *PKILL_PROCESS_REQUEST;
```

会验证MagicNumber : 

0xEE00AA77

结束进程还是使用的

ZwTerminateProcess

这个利用威力不够的原因在于多了一个进程验证

```
sub_140002C2C(Pid, &IsProtectedProcess) || !IsProtectedProcess
```

强制删除文件
，这个写法和之前介绍的IOBit的强删文件BYOVD 比较少有的强制删除文件的“IMFForceDelete.sys”很像很像...

请求数据结构

```
typedef struct _FILE_REMOVE_REQUEST {    ULONG Magic;          // 0x00: 必须等于 0xEE00AA77 (魔数)    ULONG PathByteLen;    // 0x04: 包含 NULL 结尾的宽字符路径字节数    WCHAR FilePath[1];    // 0x08: 可变长度的宽字符串 (如 L"\\??\\C:\\Windows\\System32\\...")} FILE_REMOVE_REQUEST, *PFILE_REMOVE_REQUEST;
```

读内存

请求数据结构

```
0000000 struct _READ_REQ // sizeof=0x1000000000 {                                       // XREF: READ_REQ/r00000000     PVOID ReadAddress;00000008     ULONG ReadSize;0000000C     // padding byte0000000D     // padding byte0000000E     // padding byte0000000F     // padding byte00000010 };<br  />00000010 typedef struct _READ_REQ READ_REQ;<br  />00000008 typedef struct _READ_REQ *PREAD_REQ;
```

局限功能的写
，最多写入8个字节单次，对提权来说够了

请求数据结构

```
0000000 struct _WRITE_REQ // sizeof=0x2000000000 {                                       // XREF: WRITE_REQ/r00000000     ULONG Magic;00000004     // padding byte00000005     // padding byte00000006     // padding byte00000007     // padding byte00000008     PVOID WriteAddress;00000010     ULONG_PTR Index;00000018     ULONG_PTR Value;00000020 };<br  />00000020 typedef struct _WRITE_REQ WRITE_REQ;<br  />00000008 typedef struct _WRITE_REQ *PWRITE_REQ;
```

这个写入需要注意，写入的地址有个坑

会根据你写入的Index的值进行相应的写入偏移...

如果我们在传入的请求数据中Index为0的话 实际上写入的地址是WriteAddress + 0x70写入了（不知道该软件之前的具体用意，如果要写入EPROCESS + TOKENOFFSET的时候需要注意-0x70才是正确写入到Token偏移）

其余还有一些IOCTL CODE 没看，不晓得 还有没有其他可利用点