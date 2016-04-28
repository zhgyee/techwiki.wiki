#COMMAND/RING BUFFER
Large command buffers on GPUs can buffer an entire frame of drawing commands, which allows them to overlap the work on the CPU, which generally gives a significant frame rate boost at the expense of added latency.
![Ring Buffer and its Control Structure. Source (AMD)](https://traxnet.files.wordpress.com/2011/07/cb1.png)
The above figure shows the Host and the Graphics Controller (Command Processor) connected through the Ring Buffer (RB). The RB is initialized with a fixed buffer size and both Write and Read Pointers are set to zero (empty buffer). The driver adds packets into the RB and updates the Write Pointer register inside the device. When the device reads packets, updates the Read Pointer.

#command processor
A CP keeps track of states within the GPU, updates host mapped registers and signals interrupts to inform the CPU.
In fact, CPs are (afaik) a micro-processors embedded into the GPU capable of doing most of the tasks traditionally handled by software at the driver. Contains an internal memory, can do complex logic, arithmetic operations and so on. Its capable of managing multiple command buffers, keep track of what is sent down into the GPU or update fences once the command stream has reached them.

#GPU Render model
##The CPU-GPU rendering pipeline

* glDraw function — commonly called a draw call — to trigger the actual drawing operation
* eglSwapBuffers - 
The logical rendering pipeline for Mali is therefore a three-stage pipeline of: CPU processing, geometry processing, and fragment processing stages.
![Mali pipeline](https://community.arm.com/servlet/JiveServlet/downloadImage/38-2755-6950/gles-mali.png)
Pipeline Throttling

* CPU going idle once per frame as soon as “N” is reached, blocking inside an EGL or OpenGL ES API function until the display consumes a pending buffer, freeing up one for new rendering operations.
* This same scheme also limits the pipeline buffering if the graphics stack is running faster than the display refresh rate; 

[The Mali GPU: An Abstract Machine, Part 1 - Frame Pipelining](https://community.arm.com/groups/arm-mali-graphics/blog/2014/02/03/the-mali-gpu-an-abstract-machine-part-1)
##Tile-based rendering
##Shader core architecture