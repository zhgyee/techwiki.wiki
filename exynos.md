#7420

#hwc

- hwcomposer set
```
ExynosOverlayDisplay::set
 +ExynosOverlayDisplay::postFrame
 	+ExynosOverlayDisplay::winconfigIoctl
 		+ioctl(this->mDisplayFd, S3CFB_WIN_CONFIG, win_data);

```

- config window
```
ExynosOverlayDisplay::configureHandle(){
    uint32_t offset = ((uint32_t)sourceCrop.top * handle->stride
         + (uint32_t)sourceCrop.left) * bpp / 8;
    cfg.state = cfg.S3C_FB_WIN_STATE_BUFFER;
    cfg.fd = handle->fd;
    cfg.x = x;
    cfg.y = y;
    cfg.w = w;
    cfg.h = h;
    cfg.format = halFormatToS3CFormat(handle->format);
    cfg.offset = offset;
    cfg.stride = handle->stride * bpp / 8;
    cfg.blending = halBlendingToS3CBlending(blending);
    cfg.fence_fd = fence_fd;
    cfg.plane_alpha = 255;
}
```

#display s3cfb
## init & probe
```
int create_decon_display_controller(struct platform_device *pdev) {
    init_kthread_work(&sfb->update_regs_work, s3c_fb_update_regs_handler);
    sfb->timeline = sw_sync_timeline_create("s3c-fb");

    ret = devm_request_irq(dev, dispdrv->decon_driver.fifo_irq_no,
        s3c_fb_irq, 0, "s3c_fb", sfb);
    sfb->fb_ion_client = ion_client_create(ion_exynos, "fimd");
    sfb->vsync_info.thread = kthread_run(s3c_fb_wait_for_vsync_thread,
            sfb, "s3c-fb-vsync");    
}
```
drivers/video/exynos/decon_display/decon_fb.c
## refresh window
- setup fb info & reg info
- queue work to update regs
```
s3c_fb_ioctl
case S3CFB_WIN_CONFIG:
    ret = s3c_fb_set_win_config(sfb, &p.win_data);
        case S3C_FB_WIN_STATE_BUFFER:
        ret = s3c_fb_set_win_buffer(sfb, win, config, regs);
                handle = ion_import_dma_buf(sfb->fb_ion_client, win_config->fd);
                buf = dma_buf_get(win_config->fd);
                buf_size = s3c_fb_map_ion_handle(sfb, &dma_buf_data, handle, buf, win_no);
                win->fbinfo->fix.smem_start = dma_buf_data.dma_addr + win_config->offset;
                regs->dma_buf_data[win_no] = dma_buf_data;
                regs->vidw_buf_start[win_no] = win->fbinfo->fix.smem_start;
                regs->vidw_buf_end[win_no] = regs->vidw_buf_start[win_no] + window_size;
                regs->vidw_buf_size[win_no] = vidw_buf_size(win_config->w, 
                    win->fbinfo->fix.line_length, win->fbinfo->var.bits_per_pixel);
        list_add_tail(&regs->list, &sfb->update_regs_list);
        queue_kthread_work(&sfb->update_regs_worker, &sfb->update_regs_work);

```

- workqueue thread execute
```
static void s3c_fb_update_regs_handler(struct kthread_work *work)
    s3c_fb_update_regs(sfb, data);
        __s3c_fb_update_regs(sfb, regs);
            s3c_fb_change_frame(sfb, regs, i);//update frame
        s3c_fb_wait_for_vsync(sfb, VSYNC_TIMEOUT_MSEC);//wait next vsync
        sw_sync_timeline_inc(sfb->timeline, 1);//release fence

```

- interrupts
```
static irqreturn_t s3c_fb_irq(int irq, void *dev_id)
{
    irq_sts_reg = readl(regs + VIDINTCON1);
    if (irq_sts_reg & VIDINTCON1_INT_FRAME) {
        /* VSYNC interrupt, accept it */
        writel(VIDINTCON1_INT_FRAME, regs + VIDINTCON1);
        sfb->vsync_info.timestamp = timestamp;
        wake_up_interruptible_all(&sfb->vsync_info.wait);
    }
```
- vsync
```
static int s3c_fb_wait_for_vsync_thread(void *data)
{
    struct s3c_fb *sfb = data;

    while (!kthread_should_stop()) {
        ktime_t timestamp = sfb->vsync_info.timestamp;
        int ret = wait_event_interruptible(sfb->vsync_info.wait,
            !ktime_equal(timestamp, sfb->vsync_info.timestamp) &&
            sfb->vsync_info.active);

        if (!ret) {
            sysfs_notify(&sfb->dev->kobj, NULL, "vsync");
        }
    }

    return 0;
}
```

#decon

```
static int decon_probe(struct platform_device *pdev)
{

    /* Get IRQ resource and register IRQ, create thread */
    ret = decon_int_register_irq(pdev, decon);
    if (ret)
        goto fail;
    ret = decon_int_create_vsync_thread(decon);        

    snprintf(device_name, MAX_NAME_SIZE, "decon%d", decon->id);

    /* register framebuffer */
    fbinfo = decon->windows[decon->pdata->default_win]->fbinfo;
    ret = register_framebuffer(fbinfo);
    init_kthread_worker(&decon->update_regs_worker);

    decon->update_regs_thread = kthread_run(kthread_worker_fn,
            &decon->update_regs_worker, device_name);  
    init_kthread_work(&decon->update_regs_work, decon_update_regs_handler);

    decon->timeline = sw_sync_timeline_create(device_name);
    snprintf(device_name, MAX_NAME_SIZE, "decon%d-wb", decon->id);
    decon->wb_timeline = sw_sync_timeline_create(device_name);                    
```
##  decon win config
S3CFB_WIN_CONFIG
```
static int decon_set_win_config(struct decon_device *decon,
                struct decon_win_config_data *win_data) {
        case DECON_WIN_STATE_BUFFER:
            ret = decon_set_win_buffer(decon, win, config, regs); 

        pt = sw_sync_pt_create(decon->timeline, decon->timeline_max);
        fence = sync_fence_create("display", pt);
        sync_fence_install(fence, fd);
        win_data->fence = fd;   

        list_add_tail(&regs->list, &decon->update_regs_list);
        mutex_unlock(&decon->update_regs_list_lock);
        queue_kthread_work(&decon->update_regs_worker,
                        &decon->update_regs_work);         
}

```
## decon thread
```
static void decon_update_regs_handler(struct kthread_work *work)
{
    list_for_each_entry_safe(data, next, &saved_list, list) {
        decon_update_regs(decon, data);
        decon_lpd_unblock(decon);
        list_del(&data->list);
        kfree(data);
    }
}

static void decon_update_regs(struct decon_device *decon, struct decon_reg_data *regs)
{
            decon_fence_wait(regs->dma_buf_data[i][0].fence);
    __decon_update_regs(decon, regs);
    decon_wait_for_vsync(decon, VSYNC_TIMEOUT_MSEC);
    sw_sync_timeline_inc(decon->timeline, 1);
}

```

#build
## Compile methods:

   1) uboot

      #./build.sh avl7420 uboot
   
   2) kernel
    
      #./build.sh avl7420 kernel
 
   3) android
  
      #./build.sh avl7420 platform

   4) compile all file

     #./build.sh avl7420 all

-Code commits:

      usage: (dependent tool: sudo apt-get install git-review python-pip)

      #git fetch origin master
      #git add FILE
      #git commit --amend
      #git review

-Document:

  ./docs/bsp
## kernel build
```
ROOT_DIR=~/workspace/exynos/7420/
OUT_DIR="$ROOT_DIR/out/target/product/$PRODUCT_BOARD"
OUT_HOSTBIN_DIR="$ROOT_DIR/vendor/samsung_slsi/script"
KERNEL_CROSS_COMPILE_PATH="$ROOT_DIR/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android-"
DEVICE_DIR="$ROOT_DIR/device/samsung/avl7420/"
make  avl7420_truly_dualdisp_defconfig
make menuconfig
cp .config arch/arm64/configs/avl7420_truly_dualdisp_defconfig
./build.sh avl7420 kernel
make -C $ROOT_DIR/kernel M=`pwd` ARCH=arm64 CROSS_COMPILE=$KERNEL_CROSS_COMPILE_PATH modules

```
## image burning
```
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash partition_table out/target/product/avl7420/partition
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash bootloader ./bootable/uboot/sd_fuse/isee_image_signed/signed_bootloader
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash dtb kernel/arch/arm64/boot/exynos7420-avl7420-codegen.dtb
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash kernel kernel/arch/arm64/boot/Image
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash system out/target/product/avl7420/system.img
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash ramdisk out/target/product/avl7420/ramdisk-uboot.img 
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash userdata out/target/product/avl7420/userdata.img
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot flash cache out/target/product/avl7420/cache.img
sudo /home/zhgyee/workspace/exynos/7420/out/host/linux-x86/bin/fastboot reboot
```
#
```
make -f Makefile_aarch64 CROSS_COMPILE=$KERNEL_CROSS_COMPILE_PATH
```

#trace info

#sys control
```
adb shell cat /sys/class/devfreq/exynos7-devfreq-int/available_frequencies
100000 200000 266000 334000 400000 500000 510000 520000 530000 540000 550000 560000


adb shell cat /sys/class/devfreq/exynos7-devfreq-int/min_freq

adb shell echo 550000 > /sys/class/devfreq/exynos7-devfreq-int/min_freq

cd /sys/devices/system
adb shell 
echo 4 > /sys/devices/system/march-hotplug/cl0_min_num
echo 4 > /sys/devices/system/march-hotplug/cl1_min_num

echo 544 > /sys/devices/14ac0000.mali/clock

/sys/devices/system/cpu
cat /sys/devices/10060000.tmu/curr_temp
//0-bigcore 2-gpu
#7420
```
while true; do cat /sys/devices/10060000.tmu/curr_temp && cat /sys/devices/14ac0000.mali/clock && cat /sys/class/devfreq/exynos7-devfreq-mif/cur_freq && cat /sys/class/devfreq/exynos7-devfreq-int/cur_freq && cat /sys/class/devfreq/exynos7-devfreq-disp/cur_freq && cat /sys/devices/system/cpu/online && cat /sys/devices/system/cpu/cpu*/cpufreq/cpuinfo_cur_freq && cat /sys/devices/14ac0000.mali/time_in_state /sys/devices/14ac0000.mali/utilization_stats; sleep 1; done
```
#8890
```
while true; do cat /sys/devices/14ac0000.mali/clock && cat /sys/class/devfreq/17000010.devfreq_mif/cur_freq && cat /sys/class/devfreq/17000020.devfreq_int/cur_freq && cat /sys/class/devfreq/17000030.devfreq_disp/cur_freq && cat /sys/devices/system/cpu/online && cat /sys/devices/system/cpu/cpu*/cpufreq/cpuinfo_cur_freq && cat /sys/devices/14ac0000.mali/time_in_state /sys/devices/14ac0000.mali/utilization_stats; sleep 1; done
```
while true; do cat /sys/devices/10060000.tmu/curr_temp /sys/devices/14ac0000.mali/utilization_stats; sleep 1; done

#battery temp & current
```
adb shell dmesg  | grep healthd
cat /sys/class/power_supply/battery/uevent
```
#gpu profiling

while true; do cat /sys/devices/14ac0000.mali/time_in_state /sys/devices/14ac0000.mali/utilization_stats; sleep 1; done
while true; do cat /sys/devices/14ac0000.mali/utilization_stats; sleep 1; done

```

#service
```
setprop ctl.start boost_perf
device/samsung/avl7420/conf/init.avl7420.rc
```
#screen panel parameters
```
arch/arm64/boot/dts/avl7420-dsim-codegen.dtsi
```
#sensor
```
/dev/ivr0
cd /sys/class/invensense/mpu
echo 7 > gyro_enable //enable sensor
cat gyro_enable
cat raw_gyro //gyro data output

```
#bind core
```
taskset -ap 123
```

#graphic
```
setprop debug.sf.showfps 1
```
#RTLogs
```
adb shell setprop persist.sys.logcontrol 1
adb shell reboot
```

#系统带宽消耗统计
配置内核
```
   Location:                                                                                                                                                                                 
     -> Device Drivers                                                                                                                                                                         
    -> Generic Dynamic Voltage and Frequency Scaling (DVFS) support (PM_DEVFREQ [=y])

   -> [ ]   SAMSUNG EXYNOS ppmu debug fs interface enable/disable

```
查看sys接口
```
cat /sys/kernel/debug/exynos7420_bus

total      read+write 38740126 6637683 MBps（这两个值是PPMU计数器的计数值，可以忽略）
 17.13% （MIF带宽的使用率）
total      read+write 38740126 5668081 MBps（这两个值是PPMU计数器的计数值，可以忽略）
 14.63% （INT带宽的使用率）
```
 
该结果是驱动中每隔100ms的统计结果，驱动会不停的统计。

一般情况下MIF带宽的使用率在50%以下是比较安全的，但在实时性要求比较高的系统中不一定。