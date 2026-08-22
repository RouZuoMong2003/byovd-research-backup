# BYOVD 还能使用的读写内存驱动“mtxC9CB.sys”

---

虽然签名是2013年的，测试Windows11还是可以正常加载的

驱动基本信息

设备链接

DosMtxVxd

SHA256

0414c0d5bb6ddbcc84b3d59ce411acf1ed8b17d17054c6192e0a7594b5146d60

0x9C40644C

Map 

ZwMapViewOfSection

0x9C406450

Unmap 

ZwUnmapViewOfSection

使用

IoCreateDevice创建的设备，对进程的权限无限制，现在虽然这样写的少了，但是依旧还是存在一些。

Dispatch函数

```
NTSTATUS __fastcall sub_11080(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

包装了一层

IOCTL CODE很多，这里只关注了映射对应的

Map对应的请求数据结构

```
typedef struct _MAP_REQ{  PVOID PhysicalAddress;  ULONG Size;  ULONG Flags;}MAP_REQ, *PMAP_REQ;
```

输出数据是映射的地址8字节

验证了输入长度和输出长度。看到这个想起了一个国产显卡厂家的驱动，对长度和Buffer都不验证直接用

这个标记只用于读写的话直接0即可

Unmap 输入数据为映射的地址

使用

ZwMapViewOfSection 这种map方式进行读写的驱动，在之前的介绍中有PGRHostControl也是使用这种方式，有兴趣的可以查看仓库：

PGRHostControl代码完成读写验证。