#setup ndk in eclipse
## ndk path setting
Preference->Android->ndk->ndk location

## set ndk platform etc.
application.mk
```
APP_PLATFORM := android-19

APP_ABI := armeabi-v7a

APP_STL := gnustl_static

APP_LDFLAGS := -Wl,--build-id

NDK_TOOLCHAIN_VERSION := 4.8
APP_OPTIM := release

#APP_CPPFLAGS	+= -std=c++11

APP_OPTIM := release
```
## eclipse index setting
set ndk include dir into eclipse preprocess path
