# BYOVD 内存读写驱动的“灵魂伴侣”Va2Pa

---

# 之前已经在可以任意读写内存的漏洞驱动的文章中多次提及必须要打造一套自己的代码的虚拟内存转换为物理内存地址的函数。今天发现有大神已经在项目中提供了现成的方法，及时分享给大家。

项目已经更新了这个方法（

希望多点关注和点赞星星⭐

），详情请看下文件va2pa.h

```
inline PVOID Va2Pa(PVOID VirtualAddress){ auto res = spf::memory_map::current();<br  /> if (res.has_value()) { auto mm = res.value(); return reinterpret_cast<PVOID>(mm.translate(VirtualAddress)); } return 0;}
```

代码参考自大神

redteamfortress

的github项目

PPLShade

（

由于原项目使用的是C++23的标准，本项目

使用的是vs2019不支持，目前已经修改为了C++17标准支持写法。

这个内存转换的方式主要是利用到了SuperFetch(有兴趣了解更多的需要去看下《深入解析Windows操作系统 第7版本》卷1 第五章内存管理 5.19节会对这块有详细的介绍)，这个数据主要是通过

NtQuerySystemInformation

函数获取，需要注意几个坑点。

1、需要相应的提权

```
inline bool memory_map::raise_privilege() { BOOLEAN old = FALSE; if (!NT_SUCCESS(RtlAdjustPrivilege( SE_PROF_SINGLE_PROCESS_PRIVILEGE, TRUE, FALSE, &old))) { return false; } if (!NT_SUCCESS(RtlAdjustPrivilege( SE_DEBUG_PRIVILEGE, TRUE, FALSE, &old))) { return false; } return true; }
```

2、Windows10版本问题导致需要获取的数据类型是不一样的

这点很坑，因为使用

NtQuerySystemInformation

先获取

SuperfetchMemoryRangesQuery

据时，如果数据版本信息不对，并不是传统类型返回了一个status值的错误，而是最后一个参数的返回值是0。这个查询的结构体数据要求极其严格，必须要按照相应版本去进行填写。

所以当获取版本1数据为空时我们去获取版本二

3、再次使用

NtQuerySystemInformation

获取

SystemSuperfetchInformation

数据

最后结合translate函数获取到转换后的物理地址，因为大部分的读写内存类型的漏洞驱动用到的函数参数基本上都是物理地址，这也是为什么我们需要转换的原因。

```
 // Translate a virtual address to a physical address. inline std::uint64_t memory_map::translate(void const* const address) const { // Align to the lowest page boundary. void const* const aligned = reinterpret_cast<void const*>( reinterpret_cast<std::uint64_t>(address) & ~0xFFFull); auto const it = translations_.find(aligned); if (it == end(translations_)) return 0; return it->second + (reinterpret_cast<std::uint64_t>(address) & 0xFFF); }
```

目前

中的漏洞驱动已经更新了这个方法，如果本身漏洞驱动自带的地址转换失败时会调用新的方式再次获取物理地址。

如果喜欢这个项目，还请大家多多的给星星⭐支持下

