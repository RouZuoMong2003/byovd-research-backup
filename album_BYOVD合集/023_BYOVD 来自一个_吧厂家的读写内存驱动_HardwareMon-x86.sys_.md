# BYOVD 来自一个*吧厂家的读写内存驱动"HardwareMon-x86.sys"

---

这个驱动读写方式和之前的一些读写驱动几近相同，唯一的区别就是终于不是那些一样的IOCTL CODE了。这个驱动的最新版本已经增加了一些安全验证，这里就不多做赘述。这个旧版本的驱动依旧可以在Windows11上加载利用

文件基本信息

设备链接

HdMon

SHA256

14807ce592bf8f12da8a338d7ef575ae60c2d513c5c7ecf1f276aef3b2aa627c

```
0x9C40E184u
```

读内存

```
0x9C40E188u
```

写内存

pdb

```
h:\stwork\projects\hardwa~1\source\sys\objfre_win7_amd64\amd64\HardwareMon.pdb
```

dispatch函数

```
NTSTATUS __fastcall sub_11518(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

读内存

请求数据结构

```
typedef struct  _INPUT_BUFFER_READ{	PVOID PhysicalAddress;	ULONG AlignNumer;	ULONG AlignSize;}INPUT_BUFFER_READ, * PINPUT_BUFFER_READ;
```

写内存

请求数据结构

```
typedef struct  _INPUT_BUFFER_WRITE{	PVOID	PhysicalAddress;	ULONG	AlignNumer;	ULONG	AlignSize;	BYTE    Data[ANYSIZE_ARRAY];}INPUT_BUFFER_WRITE, * PINPUT_BUFFER_WRITE;
```

读写这部分就不详细说了，应该很容易发现这部分的代码和之前公布的一个开源项目（

OpenLibSys.org的WinRing0

）的代码几近一样。

代码已经同步至仓库：

有兴趣的可以看看，给个星星⭐支持下。。。