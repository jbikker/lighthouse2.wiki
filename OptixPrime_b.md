This page describes the [render core](RenderCores) OptixPrime_b. This render core uses NVIDIA's Optix to produce path traced images of the scene supplied by the [RenderSystem](RenderSystem). For optimal performance on pre-RTX GPUs, a subsystem of Optix, Optix Prime, is used.

**Overview**

The OptixPrime_b render core consists of host code, written in C++, the Optix library, and device code, written in CUDA. The CUDA code consists of three main kernels:

* `generateEyeRays`, in `camera.cu`, which fills a device-side buffer with primary rays, to be traced by Optix.
* `shade`, in `pathtracer.cu`, which processes Optix intersection results; 
* `finalizeConnections` in `connections.cu`, which processes Optix shadow ray intersections;
* `finalizeRender`, in `finalize_shared.cu`, which averages samples and applies brightness and contrast.

The CUDA kernels are called from `rendercore.cpp`, as part of the [wavefront](https://jacco.ompf2.com/2019/07/18/wavefront-path-tracing) algorithm.

**Initialization**

The render core is initialized in the `RenderCore::Init` method in `rendercore.cpp`. The method first initializes CUDA for the most capable device (if any):

`uint device = CUDATools::FastestDevice();`\
`cudaSetDevice( device );`

Afer this, the Optix Prime context is created. The Optix Prime code will use the CUDA device that was selected. This also enables communications between CUDA and Optix Prime, which lets us prepare Optix Prime ray data using CUDA code, among other things.

`CHK_PRIME( rtpContextCreate( RTP_CONTEXT_TYPE_CUDA, &context ) );`\
`CHK_PRIME( rtpContextSetCudaDeviceNumbers( context, 1, &device ) );'

The scene that the RenderSystem provides typically consists of one or more instances of one or more meshes. Optix will build an acceleration structure for each mesh, and a top-level structure over the collection of instances. For this, we need an `RTPModel`, which we create in anticipation of the scene:

`topLevel = new RTPmodel();`\
`CHK_PRIME( rtpModelCreate( context, topLevel ) );`

The remainder of the `Init` method prepares counters, blue noise data and timing events.

**SetTarget**

Like other render cores, the OptixPrime_b core renders to an OpenGL texture, provided via the `SetTarget` method. The core needs several buffers, shared between Optix and CUDA, which are allocated when `SetTarget` is executed. `SetTarget` is executed whenever the window size changes. To prevent frequent allocation/deallocation, the `SetTarget` method reserves some extra space, which can be used to grow the render target without reallocations.

**UpdateTopLevel**

The *top level* is part of the acceleration structure that Optix uses for efficient ray/scene intersections. 
