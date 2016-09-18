#camera
## dump in HAL
```
setprop  "persist.camera.dumpimg"
#define QCAMERA_DUMP_FRM_PREVIEW    1
#define QCAMERA_DUMP_FRM_VIDEO      (1<<1)
#define QCAMERA_DUMP_FRM_SNAPSHOT   (1<<2)
#define QCAMERA_DUMP_FRM_THUMBNAIL  (1<<3)
#define QCAMERA_DUMP_FRM_RAW        (1<<4)
#define QCAMERA_DUMP_FRM_JPEG       (1<<5)

#define QCAMERA_DUMP_FRM_MASK_ALL    0x000000ff 
```
## dump in ISP
```
setprop  "persist.camera.isp.dump" 参数如下： 

    Usage: To enable dumps
    Preview: adb shell setprop persist.camera.isp.dump 2
    Snapshot: adb shell setprop persist.camera.isp.dump 8
    Video: adb shell setprop persist.camera.isp.dump 16
    To dump 10 frames again, just reset prop value to 0 and then set again 
```