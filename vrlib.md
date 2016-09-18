#draw swq
```
AppLocal::VrThreadFunction()->JavaSample::Frame()->DrawEyeViewsPostDistorted()->DrawEyeView()
															|
															v
							TimeWarpLocal::WarpSwap<----ivr_WarpSwap
									|
									|------<sync>--->WarpToScreen()
									-------<async>-->wait warp thread
```
#event seq
```
VrActivity
	+->dispatchGenericMotionEvent->nativeTouch->queue "touch" msg-+
	+->dispatchKeyEvent->nativeKeyEvent->queue "key" msg----------v
				vrMessageQueue.GetNextMessage()----AppLocal::VrThreadFunction
				|+-->AppLocal::Command
								|
								V
				IdealseePlayer::OnKeyEvent
				IdealseePlayer::Frame(input)
```

#screen coverage modify
```
// This is a product of the lens distortion and the screen size,
// but there is no truly correct answer.
//
// There is a tradeoff in resolution and coverage.
// Too small of an fov will leave unrendered pixels visible, but too
// large wastes resolution or fill rate.  It is unreasonable to
// increase it until the corners are completely covered, but we do
// want most of the outside edges completely covered.
//
// Applications might choose to render a larger fov when angular
// acceleration is high to reduce black pull in at the edges by
// TimeWarp.
		hmdInfo.lensSeparation = 0.058f/1.2f;//0.0625f;	// JDC: measured on 8/23/2014
		hmdInfo.eyeTextureFov[0] = 92.0f;
		hmdInfo.eyeTextureFov[1] = 92.0f;
```
## distortion parameters
```
hmdInfo.lens.K[0]                          = 1.0f;
hmdInfo.lens.K[1]                          = 1.0128;//1.029f;
hmdInfo.lens.K[2]                          = 1.0286;//1.0565f;
hmdInfo.lens.K[3]                          = 1.0475;//1.088f;
hmdInfo.lens.K[4]                          = 1.0697;//1.127f;
hmdInfo.lens.K[5]                          = 1.0956;//1.175f;
hmdInfo.lens.K[6]                          = 1.1258;//1.232f;
hmdInfo.lens.K[7]                          = 1.1610;//1.298f;
hmdInfo.lens.K[8]                          = 1.2024;//1.375f;
hmdInfo.lens.K[9]                          = 1.2515;//1.464f;
hmdInfo.lens.K[10]                         = 1.3107;//1.570f;
```
#warp shader
## vert shader
```
uniform mediump mat4 Mvpm;
uniform mediump mat4 Texm;
uniform mediump mat4 Texm2;

attribute vec4 Position;
attribute vec2 TexCoord;
attribute vec2 TexCoord1;
varying  vec2 oTexCoord;
void main()
{
   gl_Position = Mvpm * Position;
   vec3 left = vec3( Texm * vec4(TexCoord,-1,1) );
   vec3 right = vec3( Texm2 * vec4(TexCoord,-1,1) );
   vec3 proj = mix( left, right, TexCoord1.x );
	float projIZ = 1.0 / max( proj.z, 0.00001 );
	oTexCoord = vec2( proj.x * projIZ, proj.y * projIZ );
}
```
## fragment shader
```
uniform sampler2D Texture0;
varying highp vec2 oTexCoord;
void main()
{
	gl_FragColor = texture2D(Texture0, oTexCoord);
}
```
#Multi-view

Mobile SDK 1.0.3 adds multi-view rendering support. Multi-view rendering allows drawing to both eye views simultaneously, significantly reducing driver API overhead. It includes GPU optimizations for geometry processing.

Preliminary testing has shown that multi-view can provide:

25-50% reduction in CPU time consumed by the application
5% reduction in GPU time on the ARM Mali
5%-10% reduction in power draw
Obviously the freed up CPU time could be used to issue more draw calls. However, instead of issuing more draw calls, we recommend that applications maintain the freed up CPU time for use by the driver threads to reduce/eliminate screen tears.

While current driver implementations of multi-view primarily reduce the CPU usage, the GPU usage is not always unaffected. On the Exynos based devices, multi-view not only reduces the CPU load, but slightly reduces the GPU load by only computing the view-independent vertex attributes once for both eyes, instead of separately for each eye.

Even though there are significant savings in CPU time, these savings do not directly translate into a similar reduction in power draw. The power drawn by the CPU is only a fraction of the total power drawn by the device (which includes the GPU, memory bandwidth, display etc.).

Although all applications will have their unique set of challenges to consider, multi-view should allow most applications to lower the CPU clock frequency (CPU level) which will in turn improve power usage and the thermal envelope. However, this does not help on the Exynos based devices where CPU level 1, 2 and 3 all use the same clock frequency.

Multi-view will not be available on all Gear VR devices until driver and system updates become available.