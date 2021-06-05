# Liquid Shader
![TextureShaderGraph](https://user-images.githubusercontent.com/47026654/120729228-efa39580-c521-11eb-8bb0-b9dbefbe494f.png)
![liquiddemo](https://user-images.githubusercontent.com/48538578/120878733-a3c81d80-c601-11eb-993a-d73c9c96be69.gif)
## How to use the current iteration of the Liquid Shader (Everything subject to change)
## List of currently implemented variables

## SHADER Variables
### - Wave Density
The wave density affects the number of waves that appears on top of the water's surface
### - Wave Deform Texture:
This texture is automatically generated, and applies a deform to the top plane of the liquid to simulate waves
### - Sphere Radius
This float is used for the cropping of deformations outside of the bottle's bounds, the radius should be kept at 0.39.
### - Normal Contrast
Used for tweaking the normals of the waves
### - Height
Change the height of the liquid
### - Plane Normal
Automatically generated angle for the top of the liquid. Must be normalised.
![heightchange](https://user-images.githubusercontent.com/48538578/120878879-b858e580-c602-11eb-9903-329e73a9a1c8.gif)
### Smoothness
### Occlusion
### Alpha
This value changes the transparency of the liquid
### Specular Colour
### Liquid Colour
Change the base colour of the liquid
### Animated Texture
This texture is visible inside of the liquid
### Texture Speed
The speed that the inner texture travels around the liquid
### Foam Blend Blend Sharpness and Foam Height
These values are intrinsically linked to change the look of the foam, these will eventually be controlled by script to adapt the foam to changing heights as values will need to be adjusted to get the perfect look at all times.
### Foam Speed
The rate at which the foam texture if applied moves
### Foam Coverage
The Opacity of the Foam
### Foam Texture
The texture projected on top of the liquid to emulate foam.

## SCRIPT Variables
### Damping
The rate at which the wave wobbling returns to neutral
### Spring Stiffness
How easily the waves are manipulated
### Vertical Limit
Limits the acceleration applied to the waves

## SPRING WEIGHT VARIABLES
The Spring Weight in the hierarchy is what controls the wobbling of the liquid, adjusting the variables in the spring weight will change the way it behaves, and as such the liquid will follow. 

## Planned Features
- Effervescent bubbles
- Agitation based foam
- More realistic foam, with deformation
- Better Waves
- Better Cropping






