# BYOVD 加上SysWhispers4有没有搞头？

---

BYOVD 加上 SysWhispers4 当然很有搞头
，这是目前对抗高级 AV/EDR非常强力的组合拳。

简单来说，这个组合把

内核层

的降维打击和

用户层

的隐蔽调用结合在了一起。它们分别解决了免杀中的两个核心痛点。

## 核心逻辑：双剑合璧

你可以把 EDR 当成一个全副武装的保安。这个组合的通关思路如下：

SysWhispers4 负责“潜入”

：它在用户层（User Mode）工作。普通的 API 调用很容易被 EDR 钩子（Hooks）拦截。SysWhispers4 通过直接系统调用（Direct Syscalls）和先进的常规盲区绕过技术，让 EDR 在用户层变成“瞎子”，安全地把执行流带入内核。

BYOVD 负责“掀桌”

：它在内核层（Kernel Mode）工作。利用带有合法签名的脆弱驱动，直接获得内核最高权限。进入内核后，你可以直接关闭 EDR 的驱动程序，或者抹掉它的进程。

## 为什么说这个组合效果好？
## 1. 彻底解决用户层监控

SysWhispers4 是目前非常先进的内核调用生成工具。它不仅支持传统的直接系统调用，还支持

间接系统调用（Indirect Syscalls）

。它可以模拟合法的 

ntdll.dll

 导出函数行为。这样可以轻松绕过 EDR 对内存堆栈的检查（Stack Walking），防止触发行为审计。

## 2. 内核层拥有绝对主导权

无论用户层怎么隐藏，EDR 的核心防护都在内核（通过 

ObRegisterCallbacks

 或微过滤驱动监控）。通过 BYOVD（自带脆弱驱动），你可以直接利用合法驱动的漏洞（如内存读写漏洞），

直接修改内核数据结构

。你可以致盲 EDR、甚至直接卸载 EDR 的内核回调。

## 3. 完美的互补链条

传统痛点

：直接用 BYOVD 容易在用户层加载驱动（如调用 

NtLoadDriver

）时被 EDR 拦截。

组合优势

：用 SysWhispers4 隐蔽地调用系统底层 API 来加载 BYOVD 驱动，落地内核后再用 BYOVD 彻底打残 EDR。

## 落地时需要注意的坑

虽然方案很完美，但在实际对抗中要注意以下几点：

驱动黑名单（HVCI / Driver Blocklist）

：微软和各大 EDR 厂商现在都有“脆弱驱动黑名单”。如果你选的 BYOVD 驱动太老（比如经典的 

gdrv.sys

），可能会被系统直接拦截或拒绝加载。你需要寻找或挖掘

较新的、不在黑名单中的脆弱驱动

。

内核特征码

：BYOVD 释放驱动到磁盘、创建服务的过程具有明显的行为特征。需要结合内存加载（如果可能）或者利用白利用手段来混淆服务创建过程。

SysWhispers4 的配置

：不要盲目使用默认模板。很多大厂 EDR 已经对常见的 SysWhispers4 提取特征做了专门的规则检测。建议开启间接调用（Indirect Syscalls）并自定义混淆。

SysWhispers4中存在的一些坑点

在

SysWhispers4的介绍中

```
# Maximum evasion: all techniques combinedpython syswhispers.py --preset stealth \    --method randomized --resolve recycled \    --obfuscate --encrypt-ssn --stack-spoof \    --etw-bypass --amsi-bypass --unhook-ntdll \    --anti-debug --sleep-encrypt
```

会在当前位置生产4个文件，有点坑为什么要把.c和.asm文件同名呢？

这样会生产同样的obj文件报错呀......

所以我们需要修改下asm文件的名称

我们在利用

SysWhispers4

的时候，还是需要去修改

syswhispers.py等文件去创建我们自己的工程。

因为这个代码中提供的函数并不是很全，我需要去修改

presets.json

和

prototypes.json
 按照他们给定的格式去增加我们需要syscall的函数。

当然你也可以在运行

syswhispers.py之后在生成的文件中按照已有的规律在asm等文件中增加你所需的函数，函数一般情况都是以Hash值显现

它的HASH算法，简单的异或处理（当然异或的值你也可以自行修改，同样上面表中的函数名对应的HASH值必然是改变的）

坑点就是由于是脚本生产的，在一些汇编代码的生成上有问题

项目中目前仅采用了

```
--method egg --resolve halos_gate
```

由于我们需要和BYOVD相结合，所以相较于传统函数需要增加

```
; --- SC_NtDeviceIoControlFile (egg: placeholder replaced with syscall at runtime) ---; SCHatchEggs() replaces the EGG below with: 0F 05 90 90 90 90 90 90SC_NtDeviceIoControlFile PROC    mov r10, rcx                            ; syscall ABI: arg1 -> r10    mov eax, DWORD PTR [SC_SsnTable + 0Ch]  ; load SSN    DB 059h, 097h, 08Dh, 0B4h, 052h, 040h, 038h, 0DFh            ; EGG -- will become: syscall + 6 NOPs      retSC_NtDeviceIoControlFile ENDP
```

实际上这并不是最优的选择，最终如何选择需要你自研自己所属的一套代码。为什么会选择这种方式，在其他选项是生成的汇编代码存在内存对齐的问题，导致了NtQuerySystemInformation会返回

STATUS_DATATYPE_MISALIGNMENT

 (0x80000002)的错误。

目前代码已经更新至仓库

有兴趣的可以给星星⭐ fork下仓库。

友情提示：代码仅供参考，只是部分的函数使用了syscall的方式。如有新的BYOVD后期会同步分析更新。