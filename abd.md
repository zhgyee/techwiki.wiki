# Introduction #

Add your content here.


# Details #

# 端口占用问题 #

有时遇到占用5357端口的进程杀不掉，通过`netstat -nao|findstr "5037"`查看哪个进程占用此端口，一般是系统服务LogAndAlerts，
可以通过修改环境变量`ANDROID_ADB_SERVER_PORT`来修改adb的端口号