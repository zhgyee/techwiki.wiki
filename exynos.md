#7420
#hwc
 ```
ExynosOverlayDisplay::set
 +ExynosOverlayDisplay::postFrame
 	+ExynosOverlayDisplay::winconfigIoctl
 		+ioctl(this->mDisplayFd, S3CFB_WIN_CONFIG, win_data);


ExynosOverlayDisplay::configureHandle(){
    uint32_t offset = ((uint32_t)sourceCrop.top * handle->stride + (uint32_t)sourceCrop.left) * bpp / 8;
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

 #display
 #s3cfb
drivers/video/exynos/decon_display/decon_fb.c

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
                    regs->vidw_buf_size[win_no] = vidw_buf_size(win_config->w, win->fbinfo->fix.line_length, win->fbinfo->var.bits_per_pixel);
            list_add_tail(&regs->list, &sfb->update_regs_list);
            queue_kthread_work(&sfb->update_regs_worker, &sfb->update_regs_work);

```

```
static void s3c_fb_update_regs_handler(struct kthread_work *work)
    s3c_fb_update_regs(sfb, data);
        __s3c_fb_update_regs(sfb, regs);
            s3c_fb_change_frame(sfb, regs, i);
        sw_sync_timeline_inc(sfb->timeline, 1);

```