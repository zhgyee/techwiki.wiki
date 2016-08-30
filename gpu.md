#COMMAND/RING BUFFER
Large command buffers on GPUs can buffer an entire frame of drawing commands, which allows them to overlap the work on the CPU, which generally gives a significant frame rate boost at the expense of added latency.
![Ring Buffer and its Control Structure. Source (AMD)](https://traxnet.files.wordpress.com/2011/07/cb1.png)
The above figure shows the Host and the Graphics Controller (Command Processor) connected through the Ring Buffer (RB). The RB is initialized with a fixed buffer size and both Write and Read Pointers are set to zero (empty buffer). The driver adds packets into the RB and updates the Write Pointer register inside the device. When the device reads packets, updates the Read Pointer.

#command processor
A CP keeps track of states within the GPU, updates host mapped registers and signals interrupts to inform the CPU.
In fact, CPs are (afaik) a micro-processors embedded into the GPU capable of doing most of the tasks traditionally handled by software at the driver. Contains an internal memory, can do complex logic, arithmetic operations and so on. Its capable of managing multiple command buffers, keep track of what is sent down into the GPU or update fences once the command stream has reached them.

#GPU Render model
##The CPU-GPU rendering pipeline

* glDraw function — commonly called a draw call 
* eglSwapBuffers -— to trigger the actual drawing operation

The logical rendering pipeline for Mali is therefore a three-stage pipeline of: 
* CPU processing, 
* geometry processing, and 
* fragment processing stages.

![Mali pipeline](https://community.arm.com/servlet/JiveServlet/downloadImage/38-2755-6950/gles-mali.png)
Pipeline Throttling

* CPU going idle once per frame as soon as “N” is reached, blocking inside an EGL or OpenGL ES API function until the display consumes a pending buffer, freeing up one for new rendering operations.
* This same scheme also limits the pipeline buffering if the graphics stack is running faster than the display refresh rate; 

[The Mali GPU: An Abstract Machine, Part 1 - Frame Pipelining](https://community.arm.com/groups/arm-mali-graphics/blog/2014/02/03/the-mali-gpu-an-abstract-machine-part-1)
##Tile-based rendering
```
    foreach( tile )  
         foreach( primitive in tile )  
              foreach( fragment in primitive in tile )  
                    render fragment  
```
![Tile base rendering](https://community.arm.com/servlet/JiveServlet/downloadImage/38-2804-7079/model-tbr.png)
    
![](https://community.arm.com/servlet/JiveServlet/downloadImage/38-1250-2447/blogentry-107443-038928000+1345199199_thumb.png)

##Shader core architecture
###The Tripipe
* arithmetic operations
* memory load/store and varying access
* texture access

There is one load/store and one texture pipe per shader core, but the number of arithmetic pipelines can vary depending on which GPU you are using; most silicon shipping today will have two arithmetic pipelines, but GPU variants with up to four pipelines are also available.

###Arithmetic Pipeline
###Texture Pipeline
###Load/Store Pipeline

#GPU metrics
##Pixel Rate
Pixel rate is the maximum amount of pixels the GPU could possibly write to the local memory in one second, measured in millions of pixels per second. The actual pixel output rate also depends on quite a few other factors, most notably the memory bandwidth - the lower the memory bandwidth is, the lower the ability to get to the maximum fill rate.

The is calculated by multiplying the number of ROPs (Raster Operations Pipelines - aka Render Output Units) by the the core clock speed.

Render Output Units : The pixel pipelines take pixel and texel information and process it, via specific matrix and vector operations, into a final pixel or depth value. The ROPs perform the transactions between the relevant buffers in the local memory.

Importance : **Higher the pixel rate, higher is the screen resolution of the GPU**.

##Texel Rate
A texture element is the fundamental unit of texture space (a tile of 3D object surface).

Texel rate is the maximum number of texture map elements (texels) that can be processed per second. It is measured in millions of texels in one second

This is calculated by multiplying the total number of texture units by the core speed of the chip.

Texture Mapping Units : Textures need to be addressed and filtered. This job is done by TMUs that work in conjunction with pixel and vertex shader units. It is the TMU's job to apply texture operations to pixels.

Importance : **Higher the texel rate, faster the game renders displays demanding games fluently**.

* A pixel is the fundamental unit of screen space.
* A texel, or texture element (also texture pixel) is the fundamental unit of texture space.

##GFLOPS

Floating point operations per second (FLOPS) are increasingly becoming a critical parameter for mobile GPUs when it comes to graphics and compute performance. The FLOPS metric indicates the number crunching ability of a graphics processor and can be compared to the million instructions per second (MIPS) that a CPU can deliver.

FLOPS determine ALU shader complexity level and usually impact several elements related to rendering a scene: the complexity of animation and lighting, the complexity of pixel shading, image quality and user experience.

##Triangles Per Second
三角形输出率：单位是兆/秒，三角形输出率越高，输出率越大，在大型3D应用中越流畅。
三角形输出率主要负责描绘图形，也就是建立图形的模形；像素填充率主要负责把绘出的图形填充颜色。
三角形生成率在目前的安卓应用中并不重要，我们目前还没有看到哪个游戏或UI的帧率被限制在三角形生成率，即使是在275MHZ 30M tri/s的参考平台。尤其在分辨率不断提高，从WVGA到QHD到720P、1080P已成为主流，主要需要的是像素处理能力的提高，而非三角形(顶点)处理的能力，因为行动游戏设计的趋势是用每个像素点上的效果(用SHADER来做)来产生场景的”复杂度”，过多的三角形，带寛的需求在行动平台上目前是无法满足的。

Todays graphics APIs don't really care how many triangles you use(triangle data are stored in buffers on the GPU and the API only sends a buffer id to the GPU, it doesn't matter if it is 1 triangle or 1 billion triangles from the APIs point of view). (The APIs care about things like draw calls, state changes, etc).
 
a modern GPU can handle several billion triangles per second in theory. in practice a few hundred million per second shouldn't be a problem in the normal case.

##draw call
桌面渲染程序中一帧超过1000个draw就会让单个CPU核运行非常吃力。这种情况在移动平台会更加常见，因为移动CPU的性能比桌面CPU更差，因此现在的移动游戏中通常一个场景也就两三百个draw call

Draw calls aren't necessarily expensive. In older versions of Direct3D, many calls required a context switch, which was expensive, but this isn't true in newer versions.

The main reason to make fewer draw calls is that graphics hardware can transform and render triangles much faster than you can submit them. If you submit few triangles with each call, you will be completely bound by the CPU and the GPU will be mostly idle. The CPU won't be able to feed the GPU fast enough.

Making a single draw call with two triangles is cheap, but if you submit too little data with each call, you won't have enough CPU time to submit as much geometry to the GPU as you could have.

There are some real costs with making draw calls, it requires setting up a bunch of state (which set of vertices to use, what shader to use and so on), and state changes have a cost both on the hardware side (updating a bunch of registers) and on the driver side (validating and translating your calls that set state).

But the main cost of draw calls only apply if each call submits too little data, since this will cause you to be CPU-bound, and stop you from utilizing the hardware fully.

##GPU Limits
 
Based on this simple model it is possible to outline some of the fundamental properties underpinning the GPU performance.
 
The GPU can issue one vertex per shader core per clock
The GPU can issue one fragment per shader core per clock
The GPU can retire one pixel per shader core per clock
We can issue one instruction per pipe per clock, so for a typical shader core we can issue four instructions in parallel if we have them available to run
We can achieve 17 FP32 operations per A-pipe
One vector load, one vector store, or one vector varying per LS-pipe
One bilinear filtered texel per T-pipe
The GPU will typically have 32-bits of DDR access (read and write) per core per clock [configurable]
If we scale this to a Mali-T760 MP8 running at 600MHz we can calculate the theoretical peak performance as:
```
Fillrate:
  8 pixels per clock = 4.8 GPix/s
  That's 2314 complete 1080p frames per second!
Texture rate:
  8 bilinear texels per clock = 4.8 GTex/s
  That's 38 bilinear filtered texture lookups per pixel for 1080p @ 60 FPS!
Arithmetic rate:
  17 FP32 FLOPS per pipe per core = 163 FP32 GFLOPS
  That's 1311 FLOPS per pixel for 1080p @ 60 FPS!
Bandwidth:
  256-bits of memory access per clock = 19.2GB/s read and write bandwidth1.
  That's 154 bytes per pixel for 1080p @ 60 FPS!
```
[ref](https://community.arm.com/groups/arm-mali-graphics/blog/2014/03/12/the-mali-gpu-an-abstract-machine-part-3--the-shader-core)

#mali ddk seq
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