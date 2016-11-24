# 线程信息
ANR 发生时 AMS 会通过 ps -t 命令输出线程的状态信息,需要注意分析进程是否启动了数量异常的子线程，发生 ANR 时各个应用的内存使用量;是否启动了一些异常的进程。
此外还应注意线程的运行状态,其中 S、R 都是 PS 中常见的正常线程状态。需要特别注意的是 D 状态,在 D 状态说明进程处于不可中断的睡眠状态,此时它不会响应任何外部信号,
甚至无法用 Kill 杀死进程。处于此状态的线程通常是在等待 I/O,比如磁盘 I/O、网络 I/O 或者外设 I/O。线程短时间处于 D 状态是正常现象,但是在 I/O 瓶颈较严重的手机上如果应用连续几秒或者更长时间都处于 D 状态无法响应外部信号,就会导致 ANR。

线程状态 | 含义
------- | --------
S | 可中断的睡眠
R | 运行或就绪状态
D | 不可中断的睡眠
Z | 退出状态,作为僵尸进程等待回收
X | 退出状态,即将被回收
T | 暂停或跟踪状态

# dump process info
The easiest way is with DDMS, or the ADT plugin in Eclipse. See http://developer.android.com/tools/debugging/ddms.html for basic instructions. In short, go into the Device view, select the application you're interested in, make sure thread updates are enabled, and switch to the Threads view. You will get a live-updated list of threads in that process. Double-clicking on a thread will grab a snapshot of the current stack state.
```
% adb shell ps | grep android.calendar
u0_a6     2596  127   912804 48296 ffffffff b6f62c10 S com.google.android.calendar
[ 2596 is the process ID ]
% adb shell kill -3 2596
```
The logcat output will say something like:

I/dalvikvm( 2596): Wrote stack traces to '/data/anr/traces.txt'