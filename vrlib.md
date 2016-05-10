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

#warp shader
##vert shader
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
##fragment shader
```
uniform sampler2D Texture0;
varying highp vec2 oTexCoord;
void main()
{
	gl_FragColor = texture2D(Texture0, oTexCoord);
}
```