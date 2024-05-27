Our lighting calculations are based on the Phong reflection model, a widely used method in computer graphics to simulate the way light interacts with surfaces. This model divides the lighting into three main components: ambient, diffuse, and specular. Each component contributes to the final color of a pixel, creating a realistic representation of how light behaves in a scene.

## Ambient light

Ambient light represents the general illumination present in the scene. It is a constant term that ensures objects are visible even in areas not directly lit by a light source. This light is uniform and directionless, contributing to the base color of the object.

$$A = Ambient_{color} * Ambient_{intensity} * Object_{color}$$

## Diffuse light

Diffuse light simulates the scattering of light in many directions when it hits a rough surface. It creates the effect of a matte finish, where the brightness of the surface depends on the angle between the light source and the surface normal.

$$D = Light_{color} * Light_{brightness} * Diffuse_{factor} * Object_{color}$$

Where _Diffuse<sub>factor</sub>_ is the dot product between the light direction and the surface normal, representing the cosine of the angle between them.

## Specular Light

Specular light accounts for the bright highlights on shiny surfaces. It depends on the viewer's position and creates the appearance of a glossy finish. The intensity of the specular reflection is highest in the direction of the perfect reflection of the light source on the surface.

$$S_{fact} = (2 * N \cdot L) * N - L$$

$$S = Light_{color} * S_{fact} * Light_{brightness}$$

Where _N_ is a normal vector of the object for that point and _L_ is the (normalized) vector that goes from the light source to the point.

***

The final color for that point will be:
$$C = A + D + S$$

<img width="400" alt="Ambient light" src="https://github.com/nuferron/42-miniRT/assets/138325463/1555ae9f-584a-4758-99a7-08f9d87bcdec">
<img width="400" alt="Diffuse light" src="https://github.com/nuferron/42-miniRT/assets/138325463/bf22fb93-c644-4fad-9497-9ad0a3071dd9">

<em><small>Ambient Light</small></em>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<em><small>Diffuse Light</small></em>

<img width="400"  alt="Specular ligth" src="https://github.com/nuferron/42-miniRT/assets/138325463/9e63062a-bf01-4407-9ccc-039668783540">

<img width="400"  alt="All" src="https://github.com/nuferron/42-miniRT/assets/138325463/d34a4040-d4e4-41fa-aa4a-463f92ad5f9d">

<em><small>Specular Light</small></em></em>&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;<em><small>All Lights combined</small>