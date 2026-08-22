# BYOVD 驱动实现的驱动加载器"wifis"

---

带签名驱动用于加载映射无签名驱动，完了这个加载器真的可以用来提取特征了...

设备名称

wifis

SHA256

00833dd6f61e768ec3cfdf2bdc5ef074df07f2df8921558e4c5e5a32e97b4080

0x222000

Map Driver Data(加密的PE数据)

Dispatch 函数

```
NTSTATUS __fastcall sub_140001020(PDEVICE_OBJECT DeviceObject, IRP *Irp)
```

RC4 key的异或解密

把SystemBuffer解密

创建一个系统线程去执行需要加载的驱动文件的手动映射

执行的线程函数

```
void __fastcall StartRoutine(PVOID StartContext){  sub_140001588(StartContext, qword_140002030);  PsTerminateSystemThread(0);}
```

手动映射处理函数

```
sub_140001588
```

这里可能存在一个坑点，就是没有处理security_cookie，如果需要加载的话需要对映射的驱动做些处理...

copy_140001D80 拷贝函数

```
copy_140001D80((__m128 *)pMappingDriver, peData, *(unsigned int *)((char *)&peData[1].e_ip + e_lfanew));// copy SizeOfHeaders
```

拷贝了PE头部信息

调用 sub_140001978 将代码节/数据节拉伸映射到内存 (Section Copy)

调用 sub_1400018DC 遍历 .reloc 节修正硬编码绝对地址 (Relocation Fixup)

调用 sub_140001484 动态链接 ntoskrnl/hal 填装导入表 (IAT Fixup)

修复使用了

RtlFindExportedRoutineByName函数

```
.text:0000000140001388 sub_140001388   proc near               ; CODE XREF: sub_140001484+9D↓p.text:0000000140001388                                         ; sub_140001484+AF↓p ....text:0000000140001388.text:0000000140001388 DestinationString= _UNICODE_STRING ptr -50h.text:0000000140001388 SourceString    = word ptr -40h.text:0000000140001388 var_3C          = dword ptr -3Ch.text:0000000140001388 var_38          = dword ptr -38h.text:0000000140001388 var_34          = dword ptr -34h.text:0000000140001388 var_30          = dword ptr -30h.text:0000000140001388 var_2C          = dword ptr -2Ch.text:0000000140001388 var_28          = dword ptr -28h.text:0000000140001388 var_24          = dword ptr -24h.text:0000000140001388 var_20          = dword ptr -20h.text:0000000140001388 var_1C          = dword ptr -1Ch.text:0000000140001388 var_18          = dword ptr -18h.text:0000000140001388 var_14          = dword ptr -14h.text:0000000140001388 var_10          = dword ptr -10h.text:0000000140001388 var_C           = dword ptr -0Ch.text:0000000140001388 var_8           = dword ptr -8.text:0000000140001388 var_s0          = byte ptr  0.text:0000000140001388 arg_0           = qword ptr  10h.text:0000000140001388 arg_8           = qword ptr  18h.text:0000000140001388 arg_10          = qword ptr  20h.text:0000000140001388.text:0000000140001388                 mov     [rsp-8+arg_0], rbx.text:000000014000138D                 mov     [rsp-8+arg_8], rsi.text:0000000140001392                 mov     [rsp-8+arg_10], rdi.text:0000000140001397                 push    rbp.text:0000000140001398                 mov     rbp, rsp.text:000000014000139B                 sub     rsp, 70h.text:000000014000139F                 mov     rax, cs:qword_140004010.text:00000001400013A6                 mov     rbx, rdx.text:00000001400013A9                 mov     rdi, rcx.text:00000001400013AC                 test    rax, rax.text:00000001400013AF                 jnz     loc_140001464.text:00000001400013B5                 mov     dword ptr [rbp+SourceString], 0E397E3B1h.text:00000001400013BC                 lea     rax, [rbp+SourceString].text:00000001400013C0                 mov     [rbp+var_3C], 0E3A5E38Fh.text:00000001400013C7                 mov     edx, 0E3E3h.text:00000001400013CC                 mov     [rbp+var_38], 0E38DE38Ah.text:00000001400013D3                 mov     ecx, 1Eh.text:00000001400013D8                 mov     [rbp+var_34], 0E3A6E387h.text:00000001400013DF                 mov     [rbp+var_30], 0E393E39Bh.text:00000001400013E6                 mov     [rbp+var_2C], 0E391E38Ch.text:00000001400013ED                 mov     [rbp+var_28], 0E386E397h.text:00000001400013F4                 mov     [rbp+var_24], 0E3B1E387h.text:00000001400013FB                 mov     [rbp+var_20], 0E396E38Ch.text:0000000140001402                 mov     [rbp+var_1C], 0E38AE397h.text:0000000140001409                 mov     [rbp+var_18], 0E386E38Dh.text:0000000140001410                 mov     [rbp+var_14], 0E39AE3A1h.text:0000000140001417                 mov     [rbp+var_10], 0E382E3ADh.text:000000014000141E                 mov     [rbp+var_C], 0E386E38Eh.text:0000000140001425                 mov     [rbp+var_8], 0E3E3E3E3h.text:000000014000142C
```

这个函数异或了RtlFindExportedRoutineByName字符串，sub_140001388 实际上在后续的逻辑中，就是通过 RtlFindExportedRoutineByName 来动态获取任意内核函数地址的

这也算是一种修复导入表内核地址的方式了...

最后一步计算 pMappingDriver + AddressOfEntryPoint OEP入口点执行 (EntryPoint)

```
((void (__fastcall *)(IMAGE_DOS_HEADER *, __int64))((char *)pMappingDriver// PIMAGE_NT_HEADERS64->OptionalHeader.AddressOfEntryPoint                                                    + *(unsigned int *)((char *)pMappingDriver->e_res2 + v7)))(    pMappingDriver,    a2);
```
