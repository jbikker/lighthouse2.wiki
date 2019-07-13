# TinyApp application breakdown

The TinyApp sample application that is included with Lighthouse 2 demonstrates how the system can be used in a small application. It is also useful for starting your own application: to do this:

* copy the project folder
* rename the project files 
* replace TinyApp with your own project name in the .vcxproj file
* add your project to the solution
* set your project dependencies.

At the top of main.cpp three variables are declared:

`static RenderAPI* renderer = 0;`
`static GLTexture* renderTarget = 0;`
`static Shader* shader = 0;`

The renderer refers to the RenderSystem, which will be our contact in the Lighthouse 2 system: it loads and stores the scene, accepts scene changes, and it communicates with the render core, which is the low-level rendering component.

The renderTarget is a GLTexture. The GLTexture object is a thin wrapper around an actual texture ID (GLuint), which also stores the texture width and height. All rendering will be done to this texture. This is important, because a texture resides in GPU memory, so rendering and displaying the rendering result does not involve any CPU-GPU traffic. For a real-time system this is absolutely essential.

The shader is the shading code that is executed when the texture is presented to the user. This can be a dummy shader that simply shows the texture on a full-screen quad, or it can be a simple post-processing shader. If you need anything more, you may want to setup your own post-processing pipeline.

** Initialization

 