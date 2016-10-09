#VR 相关数据
* 最低头部转动到转动画面的显示延迟在20ms以内，假设头部转动速度为100度/秒，20ms延迟对应视野中物体转动的延迟约为2度。
* 90%的人瞳距在60-70mm范围，瞳距会影响人眼的对焦。
* 人眼视野范围水平角度124度，垂直角度120度，两眼综合的视角约为170度。面对正前方，15度为辨识区域，可明确辨识物体，15-30度为可视区域，可看清物体存在，超过30度为余光。![另一说](https://pic4.zhimg.com/c1f0a4c6597808d6f5ae43eef33281bb_b.jpg)
* 人眼像素间距(pixel space)为0.39角分（1度=60角分=3600角秒），假设视野120x120，所需要的分辨率为(120x60/0.3)^2=576万像素，1080pHD屏幕才207万像素，只有4K屏才接近人眼极限。
* FOV越大，则放大倍数也越大。
* oculus建议刷新率为75hz以上

#VR latency
VR设备的时延主要取决于四大因素：
 * 显示延时
  * 帧间延时---提高刷新率
  * 帧内延时---降低屏幕响应时间、降低余晖
 * 计算延时
 * 传输延时
 * 传感器延时

# VR wiki
XinReality is a VR and AR Wiki. Our mission is to collect, clarify and consolidate any and every bit of information related to virtual reality and augmented reality. 
[xinreality](http://xinreality.com/wiki/Category:Terms)
#VR晕动症
研究发现，用户之所以会出现晕动症，是因为内耳前庭系统的物理运动信号与虚拟现实设备产生的虚拟运动信号之间的冲突。缩小用户的视场可以帮助减少恶心的情况，但这样会造成沉浸感的损失。而哥伦比亚大学研发出了一个软件，系统会依据实际情况对用户视场进行细微调节，减少两种信号之间的冲突。
# vr performance
 * There is also a small amount of overhead involved in putting the final output frame together with distortion and TimeWarp (budget for 2 ms)
 * VR rendering throws hardware performance characteristics into sharp relief because every frame must be drawn twice, once for each eye.That means that some of the most expensive parts of the graphics pipeline cost twice as much time in VR as they would in a flat game.
 * low pixel persistence, to avoid blurring with eye motion--(no more than 3ms).We’ve found that persistence of 3 ms or less is required for presence with a 1K x 1K, 110-degree
head-mounted display. Shorter persistences will be required at higher pixel densities.
 * resolution--We’ve found that 1080p seems to be enough for presence.We expect that 1440p, or better yet 2160p would be huge steps up
 * field of view-- Presence starts to work somewhere around an 80 degree field of view, and improves significantly at least out to 110 degrees, which is the widest we’ve tested.
 * refresh rate--95hz seems to be sufficient. A somewhat lower refresh rate may be adequate,but we haven’t done the experiments yet.
 * optical
 * traking-- We’ve found that we can get presence with tracking accuracy of a millimeter in position and a quarter-degree in orientation, maintained over a volume no smaller than a meter and a half on a side.
 * latency--We’ve found that latency of 20 ms, combined with good prediction, works well, and it’s possible that latency up to 25 ms may be adequate.

#Motion-To-Photon Latency 物理运动到光学显示时延
Motion-to-Photon latency is the time needed for a user movement to be fully reflected on a display screen. If it takes 100ms to reflect your movements on the screen of your virtual reality headset when you make a movement (e.g. look to the left), the 100ms is the motion-to-photon latency.
![motion to photon](http://www.chioka.in/wp-content/uploads/2015/03/Motion-to-Photons-Latency.png)
## VR processing model 
The classic processing model for a game or VR application is:
Read user input -> run simulation -> issue rendering commands -> graphics drawing -> wait for vsync -> scanout
 * Read user input (I)
 * Run simulation (S)
 * Issue rendering commands (R)
 * Graphics drawing (G)
 * Wait for Vsync (The ‘|’)
 * Scanout (V)

![Courtesy of John Carmack from “Latency Mitigation Strategies”](http://www.chioka.in/wp-content/uploads/2015/03/render_pipeline_basic.png)
![Prevent GPU Buffering](http://www.chioka.in/wp-content/uploads/2015/03/render_pipeline_no_gpu_buffering1.png)
![Timewarping ](http://www.chioka.in/wp-content/uploads/2015/03/render_pipeline_timewarping.png)

[What is Motion-To-Photon Latency](http://www.chioka.in/what-is-motion-to-photon-latency/)

[Latency Mitigation Strategies](https://web.archive.org/web/20140719053303/http://www.altdev.co/2013/02/22/latency-mitigation-strategies/)

# graphic batching
we can actually wrap multiple meshes up into a single large array of verts and draw them individually out of the same vertex buffer object. We pay the selection cost for the whole mesh once, then issue as many draw calls as we can from meshes contained within that object. This trick, called batching, is much faster than creating a unique VBO for each mesh, and is the basis for almost all of our draw call optimization.

All of the meshes contained within a single VBO must have the same material settings for batching to work properly: the same texture, the same shader, and the same shader parameters. To leverage batching in Unity, you actually need to go a step further: objects will only be batched properly if they have the same material object pointer.

# Display Technology
## post-processing
Modern displays are also expected to perform a wide variety of processing on the incoming signal before they change the actual display elements.  A typical Full HD display today will accept 720p or interlaced composite signals and convert them to the 1920x1080 physical pixels.  24 fps movie footage will be converted to 60 fps refresh rates.  Stereoscopic input may be converted from side-by-side, top-down, or other formats to frame sequential for active displays, or interlaced for passive displays.  Content protection may be applied.  Many consumer oriented displays have started applying motion interpolation and other sophisticated algorithms that require multiple frames of buffering. 

**Some of these processing tasks could be handled by only buffering a single scan line, but some of them fundamentally need one or more full frames of buffering, and display vendors have tended to implement the general case without optimizing for the cases that could be done with low or no delay.  Some consumer displays wind up buffering three or more frames internally, resulting in 50 milliseconds of latency even when the input data could have been fed directly into the display matrix.** - See more at: https://web.archive.org/web/20140719053303/http://www.altdev.co/2013/02/22/latency-mitigation-strategies/#sthash.JqdNiA89.dpuf

A subtle latency point is that most displays present an image incrementally as it is scanned out from the computer, which has the effect that the bottom of the screen changes 16 milliseconds later than the top of the screen on a 60 fps display.  This is rarely a problem on a static display, but on a head mounted display it can cause the world to appear to shear left and right, or “waggle” as the head is rotated, because the source image was generated for an instant in time, but different parts are presented at different times.  This effect is usually masked by switching times on LCD HMDs, but it is obvious with fast OLED HMDs. - See more at: https://web.archive.org/web/20140719053303/http://www.altdev.co/2013/02/22/latency-mitigation-strategies/#sthash.JqdNiA89.dpuf

## Pixel Fill Factor
![Pixel Fill Factor](https://ksr-ugc.imgix.net/assets/001/126/559/e6412809759554c18d335384262a5fd4_original.png?v=1381666917&w=639&fit=max&auto=format&lossless=true&s=115933bb7ec56f8b9bf5ba6314e0ba01)

## Pixel Switching Time
Pixel Switching Time is the amount of time required for a pixel to switch from one color to another. switching colors very quickly, which was good, since it reduced the latency between movement and the image responding. However, it’s weakness was that it took a very long time to fully switch colors. This sometimes resulted in motion-blur effect as the frames switched, especially during quick movements of the head.
![pixel switching](http://www.chioka.in/wp-content/uploads/2015/03/pixel_switching_time.png)
In this example, the pixel switching time for this (3 x 3) display is 3ms. This is because it takes 1ms to update one line of pixels and 3 updates to update the whole display.
LCD displays have poor pixel switching time. Other technologies like OLED provide almost instantaneous response time.
## Refresh Rate
The refresh rate is the frequency the display fetches a new image to be drawn from the graphics card, which determines how long the latency to wait between each image. For a 60Hz display, the latency is calculated as (1000ms / 60Hz =) 16.67ms. This means even if the image takes zero latency to be drawn at the graphics card, and have zero pixel switching time, the image can only be updated as fast as 1 image every 16.67ms.

To decrease latency of getting an image, a higher refresh rate display is needed because latency (ms) = 1000ms / refresh rate (Hz). For instance, a 120Hz will decrease this latency to 8.33ms.
## Raster scanning
Raster scanning is the process of displaying an image by updating each pixel one after the other, rather than all at the same time, with all the pixels on the display updated over the course of one frame. **Now days the raster scan reflects the order in which pixel data is scanned out of the graphics adapter and into the display**. 

It’s necessary that pixel data be scanned into the display in some time-sequential pattern, because the video link (HDMI, for example) transmits pixel data in a stream. However, it’s not required that these changes become visible over time. It would be quite possible to scan in a full frame to, say, an LCD panel while it was dark, wait until all the pixel data has been transferred, and then illuminate all the pixels at once with a short, bright light, so all the pixel updates become visible simultaneously.

related potential solution: increase the speed of scan-out and the speed with which displays turn streamed pixel data into photons without increasing the frame rate. For example, suppose that a graphics chip could scan-out a frame buffer in 8 ms, even though the frame rate remained at 60 Hz; scan-out would complete in half the frame time, and then no data would be streamed for the next 8 ms. If the display turns that data into photons as soon as it arrives, then overall latency would be reduced by 8 ms, even though the actual frame rate is still 60 Hz. And, of course, the benefits would scale with higher scan-out rates. This approach would not improve perceived display quality as much as higher frame rates, but neither does it place higher demands on rendering, so no reduction in rendering quality is required. Like higher frame rates, though, this would only benefit AR/VR, so it is not going to come into existence in the normal course of the evolution of display technology.[ref](http://blogs.valvesoftware.com/abrash/latency-the-sine-qua-non-of-ar-and-vr/)

![Raster scanning](http://media.steampowered.com/apps/abrashblog/blog8_fig1.png)

[Raster-Scan Displays: More Than Meets The Eye](http://blogs.valvesoftware.com/abrash/raster-scan-displays-more-than-meets-the-eye/)
## VSync
All the drawing was done immediately after vsync;
If your monitor is set at a specific refresh rate, it always updates the screen at that rate, even if nothing on it is changing. On an LCD, things work differently. Pixels on an LCD stay lit until they are told to change; they don't have to be refreshed. However, because of how VGA (and DVI) works, the LCD must still poll the video card at a certain rate for new frames. This is why LCD's still have a "refresh rate" even though they don't actually have to refresh.

VSync solves this problem by creating a rule that says the back buffer can't copy to the frame buffer until right after the monitor refreshes. With a framerate higher than the refresh rate, this is fine. The back buffer is filled with a frame, the system waits, and after the refresh, the back buffer is copied to the frame buffer and a new frame is drawn in the back buffer, effectively capping your framerate at the refresh rate.
[how-vsync-works-and-why](http://hardforum.com/threads/how-vsync-works-and-why-people-loathe-it.928593/)

## Double-buffering
Double-buffering is a technique that mitigates the tearing problem somewhat, but not entirely. Basically you have a frame buffer and a back buffer. Whenever the monitor grabs a frame to refresh with, it pulls it from the frame buffer. The video card draws new frames in the back buffer, then copies it to the frame buffer when it's done. However the copy operation still takes time, so if the monitor refreshes in the middle of the copy operation, it will still have a torn image.

In double buffering 1 frame is written to the backbuffer and then flipped over to the front buffer when it is rendered and scanned out through the DAC.
VSync solves this problem by creating a rule that says the back buffer can't copy to the frame buffer until right after the monitor refreshes. With a framerate higher than the refresh rate, this is fine. The back buffer is filled with a frame, the system waits, and after the refresh, the back buffer is copied to the frame buffer and a new frame is drawn in the back buffer, effectively capping your framerate at the refresh rate.

Essentially this means that with double-buffered VSync, the framerate can only be equal to a discrete set of values equal to Refresh / N where N is some positive integer. That means if you're talking about 60Hz refresh rate, the only framerates you can get are 60, 30, 20, 15, 12, 10, etc etc. You can see the big gap between 60 and 30 there. Any framerate between 60 and 30 your video card would normally put out would get dropped to 30.

## triple-buffering
There is a technique called triple-buffering that solves this VSync problem. Lets go back to our 50FPS, 75Hz example. Frame 1 is in the frame buffer, and 2/3 of frame 2 are drawn in the back buffer. The refresh happens and frame 1 is grabbed for the first time. The last third of frame 2 are drawn in the back buffer, and the first third of frame 3 is drawn in the second back buffer (hence the term triple-buffering). The refresh happens, frame 1 is grabbed for the second time, and frame 2 is copied into the frame buffer and the first part of frame 3 into the back buffer. The last 2/3 of frame 3 are drawn in the back buffer, the refresh happens, frame 2 is grabbed for the first time, and frame 3 is copied to the frame buffer. The process starts over. This time we still got 2 frames, but in only 3 refresh cycles. That's 2/3 of the refresh rate, which is 50FPS, exactly what we would have gotten without it. Triple-buffering essentially gives the video card someplace to keep doing work while it waits to transfer the back buffer to the frame buffer, so it doesn't have to waste time. Unfortunately, triple-buffering isn't available in every game, and in fact it isn't too common. It also can cost a little performance to utilize, as it requires extra VRAM for the buffers, and time spent copying all of them around. However, triple-buffered VSync really is the key to the best experience as you eliminate tearing without the downsides of normal VSync (unless you consider the fact that your FPS is capped a downside... which is silly because you can't see an FPS higher than your refresh anyway).
## Front Buffer Rendering
a single buffer that you can render to while it is being scanned to the screen. To avoid tear lines, it is up to the application to draw only in areas of the window that aren't currently being scanned out.
[ref](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-frontbufferrendering/)



#performance hint
 * 50 – 100 draw calls per frame
 * 50k – 100k polygons per frame
 * As few textures as possible (but they can be large)
 * 1 ~ 3 ms spent in script execution (Unity Update())
 * API for throttling the CPU and GPU to control heat and battery drain.These methods allow you to choose whether the CPU or GPU is more important for your particular scene.If your game is CPU-bound, you can downclock the GPU in order to run the CPU at full speed. If your app is GPU-bound you can do the reverse. 
 * design your art to require as few draw calls as possible. A draw call is a command to the GPU to draw a mesh or a part of a mesh.
 * the driver has CPU work to do every time a new mesh is selected. It is this selection process that incurs the most overhead when issuing a draw call.
 * However, that also means that once a mesh (or, more specifically, a vertex buffer object, or VBO) is selected, we can pay the selection cost once and draw it multiple times. As long as no new mesh (or shader, or texture) is selected, the state will be cached in the driver and subsequent draw calls will issue much more quickly
 * fill-bound,meaning that the cost of filling pixels can be the most expensive part of the frame. The key to reducing fill cost is to try to draw every pixel on the screen only once.The cost here is touching pixels, so the fewer pixels you touch, the faster your frame can complete.


#reference
[Latency – the sine qua non of AR and VR](http://blogs.valvesoftware.com/abrash/latency-the-sine-qua-non-of-ar-and-vr/)

[Optimizing VR Graphics with Late Latching](https://developer.oculus.com/blog/optimizing-vr-graphics-with-late-latching/)

[Squeezing Performance out of your Unity Gear VR Game](https://developer.oculus.com/blog/squeezing-performance-out-of-your-unity-gear-vr-game/)

[Abrash dev days](http://media.steampowered.com/apps/abrashblog/Abrash%20Dev%20Days%202014.pdf)