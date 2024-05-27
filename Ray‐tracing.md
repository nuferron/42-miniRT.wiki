## What is ray-tracing?

Ray tracing is a rendering technique used to generate highly realistic images by simulating the physical behavior of light. It traces the paths of light rays as they travel through a scene, interacting with objects to produce effects such as shadows, reflections, refractions, and global illumination. This method calculates the color of pixels by following the light rays backward from the camera to the light sources, allowing for the creation of images with intricate lighting and shading details.

Unlike rasterization, which approximates these effects for real-time performance, ray tracing provides a more accurate and detailed representation of how light interacts with objects. Though traditionally more computationally intensive, advancements in hardware and algorithms are making real-time ray tracing increasingly feasible, bridging the gap between realism and performance in computer graphics.

<p align="center">
<img width="200" alt="spheres_light.rt" src="https://github.com/nuferron/42-miniRT/assets/138325463/3b209b00-db19-4546-bb00-e381f7d0f624">
<img width="230" alt="this_beautiful_place.rt" src="https://github.com/nuferron/42-miniRT/assets/138325463/a1bed25e-9af7-4733-8bd1-b1ea7aeb695b">
</p>
