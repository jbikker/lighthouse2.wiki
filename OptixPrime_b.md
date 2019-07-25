This page describes the [render core](RenderCores) OptixPrime_b. This render core uses NVIDIA's Optix to produce path traced images of the scene supplied by the [RenderSystem](RenderSystem). For optimal performance on pre-RTX GPUs, a subsystem of Optix, Optix Prime, is used.

The OptixPrime_b render core consists of host code, written in C++, the Optix library, and device code, written in CUDA. The CUDA code consists of three main kernels:

* `generateEyeRays`, in `camera.cu`, which fills a device-side buffer with primary rays, to be traced by Optix.
* `shade`, in `pathtracer.cu`, which processes Optix intersection results; 
* `finalizeConnections` in `connections.cu`, which processes Optix shadow ray intersections;
* `finalizeRender`, in `finalize_shared.cu`, which averages samples and applies brightness and contrast.

The CUDA kernels are called from rendercore.cpp, as part of the [wavefront](https://jacco.ompf2.com/2019/07/18/wavefront-path-tracing) algorithm.