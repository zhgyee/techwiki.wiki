#turn off bluetooth in adb shell super user mode (su)
adb shell service call bluetooth_manager 8
#turn on bluetooth
service call bluetooth_manager 6
#build android project with cmdline
```
$ $ANDROID_SDK/tools/android update project --name ARMVR --path . --target android-19
$ ndk-build
$ ant -q debug
$ adb install -r bin/ARMVR-debug.apk
```