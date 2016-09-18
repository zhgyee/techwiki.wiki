#TOP在big.Little下的含义(exynos 7420 example)
* x线程是绑定在小核上的，通过top看到的是小核上的使用率，不能与大核上的直接对比，CPU使用率只是一个时间统计，而大核的性能在同频率下是小核的2倍。
* 将x线程移到大核上，则CPU占用率只有1%不到。
* 小核的功耗远比大核低，所以小核高CPU使用率对功耗的贡献是不大的。

#Busybox Performance Monitoring
* iostat reports CPU, disk I/O, and NFS statistics.
* vmstat reports virtual memory statistics.
* mpstat reports processors statictics.

## iostat
```
iostat -c //Display only cpu statistics
iostat -d //Display only disk I/O statistics
iostat -n //Display only network statistics
iostat -m //Display I/O data in MB/second
iostat -p sda //Display I/O statistics only for a device
iostat 2 //Execute Every x seconds (for y number of times)
iostat 2 3 //To execute every 2 seconds for a total of 3 times, do the following.
```
## vmstat
vmstat by default will display the memory usage (including swap) 
```
vmstat -a //Display active and inactive memory
vmstat -f //Display number of forks since last boot
vmstat 2 10 //To execute every 2 seconds for 10 times, 
vmstat -m //Display slab info
vmstat -s // Display statistics in a table format
vmstat -S m //Display in MB
```
## mpstat
```
mpstat -A //displays all the information that can be displayed by the mpstat 
mpstat -P ALL //Display CPU statistics of individual CPU (or) Core
```

#net performance

[Understanding Application Performance on the Network](http://apmblog.dynatrace.com/2014/09/05/understanding-application-performance-on-the-network-conclusion/)

#graphic perf

With that in mind, here are some reasonable targets for Gear VR applications.
```
50 – 100 draw calls per frame
50k – 100k polygons per frame
As few textures as possible (but they can be large)
1 ~ 3 ms spent in script execution (Unity Update())
```
Bear in mind that these are not hard limits; treat them as rules of thumb.