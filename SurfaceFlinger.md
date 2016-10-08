# frametrack

`adb shell dumpsys SurfaceFlinger --latency “process_name”`

来进行查看近 120+(2秒)的frameReady状况，同时他也记录着display的Present 时间。

第一列为DesiredPresentTime,第二列为ActualyPresentTime，第三列为FrameReadyTime

# dump信息
参考
http://lee_3do.leanote.com/post/SurfaceFlinger%E7%9A%84dump%E4%BF%A1%E6%81%AF%E8%AF%A6%E8%A7%A3

http://blog.csdn.net/lee_3do/article/details/43016299

#transaction
```
SurfaceFlinger::onTransact
SurfaceFlinger::setTransactionState
SurfaceFlinger::setClientStateLocked

```

#display layer stack
每个display device都将display id做为display layer stack的值，每个surface都携带相应的display id(layer stack)来决定显示在哪个display上，
如将virtual display layer stack设置为0，则所有的surface layer(surface的layer stack默认都为0)都将显示到virtual display上面，这样可以实现截屏。
