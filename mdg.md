#Mali Graphics Debugger

##Android installation
```
adb push armeabi-v7a/libGLES_mgd.so /sdcard/
adb push mgddaemon /sdcard/
adb remount
cd /sdcard/
cp mgddaemon /system/bin/mgddaemon
cp libGLES_mgd.so /system/lib/egl/libGLES_mgd.so
cp /system/lib/egl/egl.cfg /system/lib/egl/egl.cfg.bak
echo "0 0 mgd" > /system/lib/egl/egl.cfg
ln -s /system/lib/egl/libGLES_mgd.so /system/lib/libGLES.so
ln -s /system/lib/egl/libGLES_mgd.so /system/lib/libEGL_mgd.so
ln -s /system/lib/egl/libGLES_mgd.so /system/lib/libGLESv1_CM_mgd.so
ln -s /system/lib/egl/libGLES_mgd.so /system/lib/libGLESv2_mgd.so
ln -s /system/lib/egl/libGLES_mgd.so /system/lib/libGLESv3_mgd.so
```
##debug step
```
adb forward tcp:5002 tcp:5002
adb shell
su
mgddaemon
```
可以实现的功能：
*单步调试运行
*capture framebuffer
*capture FBO
*查看纹理以及FBO纹理