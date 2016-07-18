#bandwidth
The power consumed reading or writing to an external DRAM will vary with system design, but it can easily be around 120mW for each 1GByte/s of bandwidth provided.    
Internal memory accesses are approximately an order of magnitude less energy intensive than this.
[ref](https://community.arm.com/groups/arm-mali-graphics/blog/2014/02/20/the-mali-gpu-an-abstract-machine-part-2)

#A53
CPU首先来看A53部分的，使用模拟负载逐步加压，测量不同核心数量、不同频率下的功耗值，然后绘出变化曲线。曲线非常平稳，说明功耗是正常变化的。单个核心在1.5GHz最高频率下只有367毫瓦，而四个核心全部满载也才刚刚超过1瓦。虽然略高于Exynos 5433，但别忘了频率也提高了200MHz，如果降低到1.3GHz的话四核满载才0.7瓦而已。电压方面，Exynos 7420最高为1037毫伏，Exynos 5433则能达到1150毫伏，因此前者在更高频率下的功耗其实更低。

#A57
大核心明显更耗电，2.1GHz满频率下单个核心最高就有1.6瓦，四核全速达到了5.5瓦。
当然，这比Exynos 5433 7.39瓦好得多了，Exynos 7420如果降低到与之相同的1.9GHz频率功耗才800mw，2.1GHz全速时也还不到1.3瓦。
#A57/A53大小核切换
Exynos 5433里边如果A53部分的负载超过50％，就会启动A57部分，而反过来如果A57部分的负载低于25％，就会切回到A53部分。   
Exynos 7420的设置有很大不同，这两个切换点分别是46.7％、20.8％。之所以非整数，正是因为三星做了更精心的调校，确保这么做效率是最高的。   
Exynos 5433会尽量保留10％的冗余空间，Exynos 7420则会保留25％，意味着后者即使在负载还不太高的时候就会启动A57。Exynos 5433的大小核切换发生在900MHz之下，Exynos 7420则高于1100MHz。

#GPU
SoC处理器来说，如果功耗超过3-4W，是不可能一直维持最高频率的，只能被迫降频，关键就在于能支撑多久、会降低多少，骁龙810就输在了这两个指标上。