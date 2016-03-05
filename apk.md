#start an unkown apk by am
1.dump apk info, find the main activity
aapt dump badging apps/VRSetting_201603021535.apk
2.start the activity by am
adb shell am start -an com.idealsee.settings/.UnityPlayerActivity
