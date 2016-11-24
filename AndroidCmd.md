# turn off bluetooth in adb shell super user mode (su)
adb shell service call bluetooth_manager 8

# turn on bluetooth
service call bluetooth_manager 6

# build android project with cmdline
```
$ $ANDROID_SDK/tools/android update project --name ARMVR --path . --target android-19
$ ndk-build
$ ant -q debug
$ adb install -r bin/ARMVR-debug.apk
```
对第三方库的引用，路径是相对的，否则可能会出现含有如下文字的异常:  
    resolve to a path with no project.properties file for project  

# adb input

* swip 
```
adb shell input swipe 500 500 0 0
```

# start activity
```
adb shell am start -an com.idealsee.settings/.UnityPlayerActivity
adb shell am start -an com.idsee.ar/.activity.HomeActivity --es video_path "/sdcard/Movies/谍影重重_2D.mp4" --ei video_type "1"
aapt dump badging apps/VRSetting_201603021535.apk
adb shell am start -an com.android.testframerate/.TestFramerateActivity
adb shell am start -an com.android.gldual/.GLDualActivity
```