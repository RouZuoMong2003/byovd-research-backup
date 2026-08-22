# BYOVD 来自安全公司的Killer

---

这期介绍的是来自一家安全公司的结束进程神器“

ProcessCtr.sys

”

该驱动程序在 \.\ProcessCtr 创建了一个没有任何 DACL（自主访问控制列表）限制的设备对象，因此任何本地用户都可以打开句柄。IRP_MJ_DEVICE_CONTROL 分发程序接收包含 4 字节 DWORD 输入（目标 PID）的 IOCTL 0x89DB202C，并在没有任何调用方验证的情况下，使用提供的 PID 依次执

行 ZwOpenProcess 和 ZwTerminateProcess。由于内核模式的调用方绕过了用户模式的访问检查，该原语可以终止系统上的任何进程，包括受 PPL（受保护进程轻量级）保护的 AV/EDR 进程。

设备名称

ProcessCtr

sha256

d64eeb940daffdc8327fb18b160c20e539088cf8407813655f59efa9fdf0022e

IOCTL

0x89DB202C

执行流程

限制了输入请求数据长度为一个DWORD 4字节

已经在最新版的Windows11上测试加载无任何异常。

代码已经更新至仓库：

喜欢的可以给仓库点亮星星⭐，谢谢

如有侵权，可联系作者删除