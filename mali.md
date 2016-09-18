# mali ddk seq
```
gl draw thread call apis-------------------------->
ddk mali-render thread submit work---------------->
gl_executor create atoms-------------------------->
ddk base layer ioct write atoms to gpu driver----->
kbase layer dispatch atoms to GPU----------------->
    kbase_jd_submit katom------------------------->
           GPU execute=======================
           IRQ<------------------------------------
    kbase_jd_done_work<----------------------------
cmarp_event_handler: WORK_COMPLETED<---------------

```
# mali render thread
##  flush

##  work completed

# mali command queue
```
cmar_create_command_queue<-----eglCreateContext

```