#eglGetProcAddress
return a GL or an EGL extension function
```
typedef void * (*PFN_GVR_FrontBuffer)(EGLSurface surface);
PFN_GVR_FrontBuffer egl_GVR_FrontBuffer = NULL;

// look for the extension
egl_GVR_FrontBuffer = (PFN_GVR_FrontBuffer) eglGetProcAddress("egl_GVR_FrontBuffer");
if (egl_GVR_FrontBuffer == NULL) {
        LOG("Not found: egl_GVR_FrontBuffer");
        gvrFrontbuffer = false;
} else {
        LOG("Found: egl_GVR_FrontBuffer");
        void * ret = egl_GVR_FrontBuffer(surface_);
        if (ret) {
                LOG("egl_GVR_FrontBuffer succeeded");
                gvrFrontbuffer = true;
        } else {
                WARN("egl_GVR_FrontBuffer failed");
                gvrFrontbuffer = false;
        }
}

```
# egl sync
```

    EGLSyncKHR eglCreateSyncKHR(
                        EGLDisplay dpy,
                        EGLenum type,
                        const EGLint *attrib_list);

    EGLBoolean eglDestroySyncKHR(
                        EGLDisplay dpy,
                        EGLSyncKHR sync);

    EGLint eglClientWaitSyncKHR(
                        EGLDisplay dpy,
                        EGLSyncKHR sync,
                        EGLint flags,
                        EGLTimeKHR timeout);

    EGLBoolean eglSignalSyncKHR(
                        EGLDisplay dpy,
                        EGLSyncKHR sync,
                        EGLenum mode);

    EGLBoolean eglGetSyncAttribKHR(
                        EGLDisplay dpy,
                        EGLSyncKHR sync,
                        EGLint attribute,
                        EGLint *value);
```
[ref](https://www.khronos.org/registry/egl/extensions/KHR/EGL_KHR_reusable_sync.txt)