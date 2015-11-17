# adb shell提示“error: insufficient permissions for device”解决办法：
1. 在.android/adb_usb.ini文件中加上0x1782
2. 添加/etc/udev/rules.d/51-android.rules文件，内容为（SUBSYSTEM=="usb", ATTRS{idVendor}=="1782", ATTRS{idProduct}=="5d24",MODE="0666"）
3. sudo chmod a+x 51-android.rules
4. sudo service udev restart
Note:idVendor/idProduct get from lsusb
http://blog.csdn.net/test162543/article/details/8523466# Introduction #

# 端口占用问题 #

有时遇到占用5357端口的进程杀不掉，通过`netstat -nao|findstr "5037"`查看哪个进程占用此端口，一般是系统服务LogAndAlerts，
可以通过修改环境变量`ANDROID_ADB_SERVER_PORT`来修改adb的端口号
