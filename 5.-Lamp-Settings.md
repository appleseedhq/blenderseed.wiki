Blender's native point, sun, and spot lamps are directly supported by blenderseed.  Hemi lamps are converted to directional lights upon export.  

A few parameters are common to all lamp types:  
* **Radiance:** The color of the light emitted by the lamp.   
* **Radiance Multiplier:** Effectively a control for lamp brightness.  
* **Cast Indirect Light:** Enables the lamp to cast indirect light.  
* **Importance Multiplier:** Importance sampling multiplier for scenes consisting of multiple lights / emissive materials of varying size.  Setting this value higher for smaller lights / emissive materials can reduce noise.

## Point
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/25_blenderseed_point.png)  

## Sun  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/26_blenderseed_sun.png)  
* **Turbidity:** A measure of the haziness of the sun model.  If physical sky is being used for environment lighting, the sun lamp's turbidity value is overridden by the physical sky's turbidity value.    

## Spot  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/27_blenderseed_spot.png)  
Spot lamps support textures for the Radiance and Radiance Multiplier properties (gobos). 
* **Inner Angle:** The inner cone size of the spot light relative to the outer angle (same as "Blend" in Blender Internal: modifies the softness of the spot light's  edge)  
* **Outer Angle:** The outer cone size of the spot light (the overall size of the spot's cone)
* **Tilt Angle:** Angle by which to rotate the texture within the cone of the spot light.

## Hemi  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/28_blenderseed_hemi.png)  
Hemi lamps are converted to directional lights upon export.

## Area  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/29_blenderseed_area.png)  
Area lamps are unsupported by appleseed.  Instead, create a simple plane and assign it an appleseed material with Light Emission enabled.