# 解决chrome不能显示thread info

打开trace.html，删除所有window.history的函数

#atrace
```
adb shell atrace -b 10000 -c am shedgfx view --async_start > C:\Users\user1\Desktop\log.txt 

adb shell atrace -b 10000 -c am shedgfx view --async_dump  > C:\Users\user1\Desktop\log.txt 

adb shell atrace -b 10000 -c am shedgfx view --async_stop > C:\Users\user1\Desktop\log.txt 
```
#systrace with atrace
 - modify atrace source, add new trace categories
```
static const TracingCategory k_categories[] = {
    { "display",    "Kernel display", 0, {
        { REQ,      "/sys/kernel/debug/tracing/events/display/enable" },
        { REQ,      "/sys/kernel/debug/tracing/events/display/window_update/enable" },
        { REQ,      "/sys/kernel/debug/tracing/events/display/update_windows/enable" },
        { REQ,      "/sys/kernel/debug/tracing/events/display/sync_windows/enable" },
    } },
}
```
 - compile & push atrace
 - using systrace with new categ
```
python systrace.py --time=10 -o mynewtrace.html gfx display view workq
```
 - open mynewtrace.html with subl editor
 analysing tracing result
  	- workq seq:
```
Binder_2-215   (  149) [002] d..2  8398.837669: workqueue_queue_work: work struct=ee5bc404 function=tegra_dc_ext_flip_worker workqueue=eb7524c0 req_cpu=4 cpu=4294967295
Binder_2-215   (  149) [002] d..2  8398.837676: workqueue_activate_work: work struct ee5bc404
kworker/u8:0-6     (    6) [001] ...1  8398.837712: workqueue_execute_start: work struct ee5bc404: function tegra_dc_ext_flip_worker
kworker/u8:0-6     (    6) [001] ...1  8398.841390: workqueue_execute_end: work struct ee5bc404
```
 	- user space function call
 ```
Binder_2-215   (  149) [002] ...1  8398.837201: tracing_mark_write: B|149|hwc_prepare_display
Binder_2-215   (  149) [002] ...1  8398.837304: tracing_mark_write: E
 ```
