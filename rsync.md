# Introduction #

rsync表示 remote sync，其用于在本地或与远程主机间进行文件或目录备份。


# Details #
示例：
```
rsync -vaLW --timeout=60 --contimeout=60 rsync://fate.ffmpeg.org/fate-suite/ $(SAMPLES)
```

# 参考 #

http://www.cnblogs.com/bangerlee/articles/3003243.html