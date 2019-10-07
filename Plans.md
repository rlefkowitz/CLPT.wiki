# Planned Future Changes

## Optimizations
Further optimizations could be implemented to improve the speed and efficiency of CLPT
### Acceleration structures
- SBVH (Stich et al. 2009) has been shown to have an identical worst-case performance to the SAH BVH, while boasting a significant increase in best-case performance
### GPU utlization
- Minimize branching to reduce execution divergence
- Optimize memory alignment
- Use local memory more often
  - Currently using global memory to store geometry data and constant memory to store material data
  - Local memory has been shown to be accessible up to 100x faster than global memory, though is certainly limited in size
- Reduce Idle Threads
  - It is likely that with local group sizes larger than several pixels, many threads will escape the scene early or terminate early due to Russian Roulette
    - As a result, these threads are idling, which will worsen the consequences of execution divergence
### Should explore Wavefront Path Tracing (Laine et al. 2013)
-Better streamlines the path tracing pipeline for GPU usage

## Features
There are many features which could be implemented to increase the user experience, photorealism, and capabilities of CLPT
### Volumetric Path Tracing
- Would improve realism of scenes and make available many complex materials
- Though it would certainly cause some additional latency and high-frequency noise would be more prevalent
### Conductive materials (i.e. Metal)
- Certainly feasible for the renderer