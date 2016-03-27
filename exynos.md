#7420
#hwc
ExynosOverlayDisplay::set
 +ExynosOverlayDisplay::postFrame
 	+ExynosOverlayDisplay::winconfigIoctl
 		+ioctl(this->mDisplayFd, S3CFB_WIN_CONFIG, win_data);

 ```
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
