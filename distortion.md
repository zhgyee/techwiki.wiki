#Distortion correction methods
In most VR software, this reverse distortion is performed by rendering each eye-camera into a separate render target and then warping that image in a post process effect – 
 * either in a *pixel shader*, 
 * or by projecting the render target onto a warped mesh – and rendering the final output to the screen.
 * [Brian](https://ustwo.com/blog/vr-distortion-correction-using-vertex-displacement) demonstrates a technique which performs the distortion ahead of time in the *vertex shader* of each object in the scene

#Distortion Correction algotithim
![](http://i.stack.imgur.com/3tSYq.png)    
[see the detail](http://stackoverflow.com/questions/6199636/formulas-for-barrel-pincushion-distortion)    
[wiki](https://en.wikipedia.org/wiki/Distortion_(optics)#Software_correction)

