#introduce
TimeWarp provides intermediate frames based on very recent head pose information when your game starts to slow down. It works by distorting the previous frame to match the more recent head pose, and while it will help you smooth out a few dropped frames now and then, it’s not an excuse to run at less than 60 frames per second all the time. If you see black flickering bars at the edges of your vision when you shake your head, that indicates that your game is running slowly enough that TimeWarp doesn’t have a recent enough frame to fill in the blanks.

#Why warp?
Now we consider one of the keystones of this combination, the Timewarp process. Due to the comparatively gradual changes of scene in an immersive VR application, the image changes between views by a small and therefore, relatively predictable amount. Warping is basically shifting an image rendered at an older head location to match a newer one. This partially decouples the application frame rate from the refresh rate and allows the system to enforce a latency guarantee that some applications may not provide. This shifting can account for changes in head rotation but not head position or scene animation. It’s therefore something of an approximation but provides an effective safety net and also enables an application running at 30 FPS to appear (at least in part) as if it’s tracking the users head at 60 FPS or above.[ref](https://community.arm.com/groups/arm-mali-graphics/blog/2016/03/01/virtual-reality-blatant-latency-and-how-to-avoid-it)

# Timewarp
"Time Warp: Any pixel on the screen, along with the associated depth buffer value, can be converted back to a world space position, which can be re-transformed to a different screen space pixel location for a modified set of view parameters."
its just adjusting the angle not position
You need the depth buffer to adjust either. The reason translation is ignored and only angle is adjusted is to avoid the occlusion problem.
# Depth info
Dept information could be embedded into the rbg pixel data send to the device. Lets say 24bit pixel uses 6 bit dept information (using lowest 2 bits per color r,b,g). Maybe hdmi has some alpha channel or higher bit/pixel settings, don't know. Also there are unused area's of the screen that can be used for sending depth information.
If that all isn't possible, you could even get depth info out of the stereo image itselve. And even for a single image you can get dept info like in ptam/dtam or Hyperlapse
So I think it is still possible.

#algorithm impl
* create texture transform matrix from new orientation
`Texm = TexCoordsFromTanAngles * warp`

*  calculate texture point coord
`vec3 left = Texm * vec4(TexCoord,-1,1)`

* Transform texture point from 3D to 2D 
`oTexCoord = vec2( proj.x * projIZ, proj.y * projIZ )`

Points on the screen are mapped by a distortion correction
function into ( TanX, TanY, 1, 1 ) vectors that are transformed
by this matrix to get ( S, T, Q, _ ) vectors that are looked
up with texture2dproj() to get texels.

`( S, T, Q, _ ) = (0.5f*x/tanHalfFov+0.5, 0.5f*y/tanHalfFov+0.5, 1.0f, 0.0f)`
```
inline ovrMatrix4f TanAngleMatrixFromFov( const float fovDegrees )
{
	const float tanHalfFov = tanf( 0.5f * fovDegrees * ( M_PI / 180.0f ) );
	const ovrMatrix4f tanAngleMatrix =
	{ {
		{ 0.5f / tanHalfFov, 0.0f, -0.5f, 0.0f },
		{ 0.0f, 0.5f / tanHalfFov, -0.5f, 0.0f },
		{ 0.0f, 0.0f, -1.0f, 0.0f },
		{ 0.0f, 0.0f, -1.0f, 0.0f }
	} };
	return tanAngleMatrix;
}
```

vrlib shader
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

[C# time warping code impl](http://pastebin.com/pTMSnaiW)
time warp 核心思想：
* 通过z-buffer和fov恢复图像原始坐标(x, y, z-depth)
* 将新变换应用于恢复后的坐标上
* 将变换后的坐标通过除以新的z坐标转换为新的2D图像坐标(x',y')
outline
```
double centerZ = depthMap[i];//origin image depths
PointF vertex = TransformImagePoint(rotateDegreesX, rotateDegreesY, zTranslate, xTranslate, x, y, centerZ, out newZ);
```
restore orignal coord 
```
double centerZ = depthMap[i]
scalex = 2 * Math.Tan(fovDegreesHorizontal * Math.PI / 180 / 2) * zscale;
scaley = 2 * Math.Tan(fovDegreesVertical * Math.PI / 180 / 2) * zscale;
x = (x / scalex) * (imageWidth) + (imageWidth / 2);//image space to wordspace
y = (y / scaley) * (imageHeight) + (imageHeight / 2);
```
transform point with new rotate
```
private static PointF TransformImagePoint(double rotateDegreesX, double rotateDegreesY, double zTranslate, double xTranslate, double x, double y, double z, out double newZ)
{
	// z /= Math.Sqrt(1*1+Math.Sqrt(x*x+y*y));
	ImageSpaceToWorldSpace(x, y, out x, out y);
	TransformPoint(zTranslate, xTranslate, rotateDegreesX, rotateDegreesY, ref x, ref y, ref z);
	WorldSpaceToImageSpace(ref x, ref y);
	PointF transformedScreenPoint = new PointF((float)x, (float)y);
	newZ = z;
	return transformedScreenPoint;
}
```

```
private static void TransformPoint(double zTranslate, double xTranslate, double rotateDegreesX, double rotateDegreesY, ref double x, ref double y, ref double z)
{
	double sina, cosa;

	x *= z;
	y *= z;
	z += zTranslate;

	x -= xTranslate;

	if (rotateDegreesX != 0.0)
	{
		sina = Math.Sin(rotateDegreesX * Math.PI / 180);
		cosa = Math.Cos(rotateDegreesX * Math.PI / 180);
		double xnew = x * cosa - z * sina;
		double znew = x * sina + z * cosa;
		x = xnew; z = znew;
	}

	if (rotateDegreesY != 0.0)
	{
		sina = Math.Sin(rotateDegreesY * Math.PI / 180);
		cosa = Math.Cos(rotateDegreesY * Math.PI / 180);
		double ynew = y * cosa - z * sina;
		double znew = y * sina + z * cosa;
		y = ynew; z = znew;
	}

	z -= zTranslate;
	x /= z;
	y /= z;
}
```

# ref
[mobile timewarp overview](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-timewarp-overview/)

[Post-Rendering 3D Warping](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.13.1789&rep=rep1&type=pdf)