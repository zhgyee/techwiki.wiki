#LENS DISTORTION
In most VR software, this reverse distortion is performed by rendering each eye-camera into a separate render target and then warping that image in a post process effect – 
 * either in a pixel shader, 
 * or by projecting the render target onto a warped mesh – and rendering the final output to the screen.
 * [Brian](https://ustwo.com/blog/vr-distortion-correction-using-vertex-displacement) demonstrates a technique which performs the distortion ahead of time in the vertex shader of each object in the scene
