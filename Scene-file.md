In the scene file, the user has to include information about the ambient lightning, the light and the camera. Each sub-element must be separated by at least one space or tabulation:
* Ambient Light (A):
  + Intensity or ratio `[0.0 - 1.0]`
  + Color in RGB format `[0-255]`
* Light (L):
  + Position `[x,y,z]`
  + Intensity `[0.0 - 1.0]`
  + Color in RGB format `[0-255]`
* Camera (C):
  + Position `[x,y,z]`
  + Normalized orientation vector `[x,y,z]`
  + Horizontal field of view in degrees `[0-180]`

If any of these points is missing, the scene is not valid. As part of the bonus, light can be repeated.

As for the figures, our ray-tracer can process spheres, cylinders, planes and cones:

* Spheres (sp):
  + Center's position `[x,y,z]`
  + Diameter
  + Color in RGB format `[0-255]`
* Cylinders (cy):
  + Center's position `[x,y,z]`
  + Normalized orientation vector `[x,y,z]`
  + Diameter
  + Height
  + Color in RGB format `[0-255]`
* Planes (pl):
  + A point that belongs to the plane `[x,y,z]`
  + Normalized orientation vector `[x,y,z]`
  + Color in RGB format `[0-255]`
* Cones (cn):
  + Vertex's position `[x,y,z]`
  + Normalized orientation vector `[x,y,z]`
  + Color in RGB format `[0-255]`

There can be as many figures as you want in the scene, however, the more figures, the slower the program will be.

>[!NOTE]
>Although we expect the normalized orientation vector to be, well, normalized, if the user an _unnormalized_ vector, <ins>we will normalize it</ins> and a warning will be displayed on the terminal.

>[!TIP]
>Checkout our [tests](https://github.com/nuferron/42-miniRT/tree/main/tests) to see some examples of valid and invalid scene files!