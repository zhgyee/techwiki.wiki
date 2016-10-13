#VR HAL
##Low sensor latenc
##Low display latency
SurfaceFlinger single-buffered mode
setSingleBufferMode()
Surface::setAutoRefresh()

commit ccdfd60d79a8b7f1ed6401d0f2e8e29166a10584
Author: Pablo Ceballos <pceballos@google.com>
Date:   Wed Oct 7 15:05:45 2015 -0700

    BQ: Add support for single buffer mode
    
    - Adds a single buffer mode to BufferQueue. In this mode designate the
      first dequeued buffer as the shared buffer. All calls to dequeue()
      and acquire() will then return the shared buffer, allowing the
      producer and consumer to share it.
    - Modify the buffer slot state tracking. Add a new SHARED state for
      the shared buffer in single buffer mode. Also track how many times
      a buffer has been dequeued/queued/acquired as it's possible for a
      shared buffer to be both dequeued and acquired at the same time, or
      dequeued/acquired multiple times. This tracking is needed to know
      when to drop the buffer out of the SHARED state after single buffer
      mode has been disabled.
    - Add plumbing for enabling/disabling single buffer mode from Surface.
    

##Low-persistence display
BRIGHTNESS_MODE_LOW_PERSISTENCE

##Consistent performance of the GPU and CPU
"top-app" cpuset

##Required EGL extensions must be present
* EGL_ANDROID_create_native_client_buffer, 
* EGL_ANDROID_front_buffer_auto_refresh,
* EGL_EXT_protected_content,
* EGL_KHR_mutable_render_buffer,
* EGL_KHR_reusable_sync, and EGL_KHR_wait_sync.

#cpuset
set_cpuset_policy()
	add_tid_to_cgroup()
