# 利用BYOVD内存读写驱动，获取lsass进程的dmp文件

---

项目仓库：

喜欢的话，多多的给星星⭐支持这个项目

dump lsass进程的目的是通过dmp文件，使用一些工具进行解析可以获取到登录凭证等。解析就不多介绍了，这里介绍的是如果通过具备读写内存功能的BYOVD驱动来实现对lsass进程的dmp文件生成。

如何生产dmp文件采用的是API : 

MiniDumpWriteDump

```
BOOL MiniDumpWriteDump(  [in] HANDLE                            hProcess,  [in] DWORD                             ProcessId,  [in] HANDLE                            hFile,  [in] MINIDUMP_TYPE                     DumpType,  [in] PMINIDUMP_EXCEPTION_INFORMATION   ExceptionParam,  [in] PMINIDUMP_USER_STREAM_INFORMATION UserStreamParam,  [in] PMINIDUMP_CALLBACK_INFORMATION    CallbackParam);
```

由于lsass进程是个保护进程，利用BYOVD 主要是删除进程保护属性，在进程失去保护属性之后，再次获取到进程句柄（一定要具备读属性）这样才能顺利的生产所需的dmp文件。

测试环境：Windows10  build : 19045

去除进程保护属性，通过驱动写内存修改
EPROCESS
中的 涉及到保护属性的几个字段

```
UCHAR SignatureLevel;                //0x878UCHAR SectionSignatureLevel;         //0x879struct _PS_PROTECTION Protection;    //0x87a  19045 //0x1 bytes (sizeof)struct _PS_PROTECTION{    union    {        UCHAR Level;                                                        //0x0        struct        {            UCHAR Type:3;                                                   //0x0            UCHAR Audit:1;                                                  //0x0            UCHAR Signer:4;                                                 //0x0        };    };}; 
```

先保存了之前的保护属性可以用于还原

同目录保存dmp文件便于查询

执行dmp

为什么进程句柄必须包含读属性（

PROCESS_VM_READ

）是因为如果不具备，

MiniDumpWriteDump会执行失败，

GetLastError() 的值为

0x80070005 （拒绝访问）

有了dmp文件使用pypykatz等解析即可，这里不做使用说明了。

代码已更新到仓库

中，请多多关注，点亮星星⭐