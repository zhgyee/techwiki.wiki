# Introduction #

Add your content here.


#GL error leak issue
// glFinish() need dequeue buffer, and it is not 100% success   373
// It generates gl error sometimes, this error will be there374
// until glGetError called. Call GLUtils::dumpGLErrors to clean 375
// the error in case it leaks to other functions376
GLUtils::dumpGLErrors();

# FBO
* render to texture
* offscreen rendering

There are two types of framebuffer-attachable images; texture images and renderbuffer images. If an image of a texture object is attached to a framebuffer, OpenGL performs "render to texture". And if an image of a renderbuffer object is attached to a framebuffer, then OpenGL performs "offscreen rendering".

http://www.songho.ca/opengl/gl_fbo.html

# Shader
* texture2D() --2D texture lookup
返回请求位置的像素值。

http://www.shaderific.com/glsl-functions/

# Reference #

比较简明的教程，适合入门

http://open.gl/

入门教程

http://duriansoftware.com/joe/An-intro-to-modern-OpenGL.-Chapter-4:-Rendering-a-Dynamic-3D-Scene-with-Phong-Shading.html

有很多的教程和练习

http://en.wikibooks.org/wiki/OpenGL_Programming
