# adb shell提示“error: insufficient permissions for device”解决办法：
1. 在.android/adb_usb.ini文件中加上0x1782
2. 添加/etc/udev/rules.d/51-android.rules文件，内容为（SUBSYSTEM=="usb", ATTRS{idVendor}=="1782", ATTRS{idProduct}=="5d24",MODE="0666"）
3. sudo chmod a+x 51-android.rules
4. sudo service udev restart
Note:idVendor/idProduct get from lsusb
http://blog.csdn.net/test162543/article/details/8523466