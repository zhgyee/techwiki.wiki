#introduce
TimeWarp provides intermediate frames based on very recent head pose information when your game starts to slow down. It works by distorting the previous frame to match the more recent head pose, and while it will help you smooth out a few dropped frames now and then, it’s not an excuse to run at less than 60 frames per second all the time. If you see black flickering bars at the edges of your vision when you shake your head, that indicates that your game is running slowly enough that TimeWarp doesn’t have a recent enough frame to fill in the blanks.

# Timewarp
"Time Warp: Any pixel on the screen, along with the associated depth buffer value, can be converted back to a world space position, which can be re-transformed to a different screen space pixel location for a modified set of view parameters."
its just adjusting the angle not position
You need the depth buffer to adjust either. The reason translation is ignored and only angle is adjusted is to avoid the occlusion problem.
# Depth info
Dept information could be embedded into the rbg pixel data send to the device. Lets say 24bit pixel uses 6 bit dept information (using lowest 2 bits per color r,b,g). Maybe hdmi has some alpha channel or higher bit/pixel settings, don't know. Also there are unused area's of the screen that can be used for sending depth information.
If that all isn't possible, you could even get depth info out of the stereo image itselve. And even for a single image you can get dept info like in ptam/dtam or Hyperlapse
So I think it is still possible.
# ref
[mobile timewarp overview](https://developer.oculus.com/documentation/mobilesdk/latest/concepts/mobile-timewarp-overview/)

[Post-Rendering 3D Warping](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.13.1789&rep=rep1&type=pdf)