#PPI
Samsung 2.5K Quad HD 2560x1440 Display, Rendering with 577 pixels per inch (ppi)    
AUO 2160x1200 434ppi

#AMOLED余晖问题
OLED的屏需要让供应商去做插黑，才能解决余辉问题
因为像素从黑到白的响应时间最长，所以拖影和余晖问题取决于此最长响应时间。
#raster scan
the raster scan reflects the order in which pixel data is scanned out of the graphics adapter and into the display. There’s no reason that the scan-in has to proceed in that particular order, but on most devices that’s what it does, although there are variants like scanning columns rather than rows, scanning each pair of lines in opposite directions, or scanning from the bottom up. If you could see events that happen on a scale of milliseconds (and, as we’ll see shortly, under certain circumstances you can), you would see pixel updates crawling across the screen in raster scan order, from left to right and top to bottom.

It’s necessary that pixel data be scanned into the display in some time-sequential pattern, because the video link (HDMI, for example) transmits pixel data in a stream. However, it’s not required that these changes become visible over time. It would be quite possible to scan in a full frame to, say, an LCD panel while it was dark, wait until all the pixel data has been transferred, and then illuminate all the pixels at once with a short, bright light, so all the pixel updates become visible simultaneously. I’ll refer to this as **global display**, and, in fact, it’s how some LCOS, DLP, and LCD panels work.

your perception will be based on whatever pattern is actually produced on your retina by the photons emitted by the image.
the eye is smoothly tracking the image, so it’s moving to the right at 60 degrees/second relative to the display. (Note that 60 degrees/second is a little fast for smooth pursuit without saccades, but the math works out neatly on a 60 Hz display, so we’ll go with that.) The topmost pixel in the vertical line is displayed at the start of the frame, and lands at some location on the retina. Then the eye continues moving to the right, and the raster continues scanning down. By the time the raster reaches the last scan line and draws the bottommost pixel of the line, it’s something on the order of 15 ms later, and here we come to the crux of the matter – the eye has moved about one degree to the right since the topmost pixel was drawn. (Note that the eye will move smoothly in tracking the line, even though the line is actually drawn as a set of discrete 60 Hz samples.)
![Figure 4](http://media.steampowered.com/apps/abrashblog/blog8_fig4.png)
Note that for clarity, Figure 4 omits the retinal image flipping step and just incorporates its effects into the final result. The slanted pixels are shown at the locations where they’d be perceived; the pixels would actually land on the retina offset in the opposite direction, and reversed vertically as well, due to image inversion, but it’s the perceived locations that matter.

#display pipeline
display soc在硬件上，从framebuffer到panel的video stream流会经过一条pipeline，这条pipeline一般由plane，controller，encoder，panel组成。最前端的plane为多个head的机制提供了单独的framebuffer支持，不同的plane（图层）可以接入不同的display device如hdmi，dsi，vga显示不同的内容；controller负责从framebuffer中的指定区域读取像素，驱动各种需要的PLL，时钟（pixel clock等），如果controller支持多个overlay，controller还要管理overlay的叠加工作；encoder负责将并行的pixel/clock信号转换为终端显示设备需要的串行信号等如DSI，HDMI，最后的panel则是接收输入的pixel/clock信号驱动行列驱动器在玻璃上‘显示’图像，如图：
```
+-------------------------------------------------+
| +------------+   +-----------+   +------------+ | +-----------+
| |            |   | Display   |   | Encoder    | | |           |
| | Plane      +---+ Controller+---+ (HDMI,DSI) +-+-+  Panel    |
| |            |   |           |   |            | | |           |
| +------------+   +-----------+   +------------+ | +-----------+
+-------------------------------------------------+ 
```           
这些block除了最后的panel属于external device以外，其他都以ip的形式集成到主控制器的soc里了，同一系列的芯片不同版本的soc可能只是对不同版本的ip block的组合而已，所以，为了代码复用，一般soc vendor的driver在设计时为每个block都设计了自己的驱动对象struct device_driver和由该驱动管理的设备类struct deice的定义，具体的设备实例然后被板级的bringup code动态地‘注册’进系统，driver在probe它们时为其分配必要的资源和注册各自的hook callback函数，比如响应上面的用户对blank属性设置的请求的on/off函数。pipeline也决定了控制函数的调用顺序，比如on/off处理函数，在on系统请求被调用时，就要先调用最上级的plane_on_callback，最后调用最下级的panel_on_callback；如果是off系统请求时，顺序就完全相反。

#DECON functions
* Composites input images
* Optionally enhances and compresses composited images
* Generates video timing signals such as VSYNC, HSYNC, DE
