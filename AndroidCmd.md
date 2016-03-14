#turn off bluetooth in adb shell super user mode (su)
adb shell service call bluetooth_manager 8
#turn on bluetooth
service call bluetooth_manager 6