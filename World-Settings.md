In the World tab of Blender's Properties window, an Environment panel allows the user to select environment illumination colors, textures for Image Based Lighting, or Physical Sun/Sky models.  

## Color  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/6_blenderseed_world.png)  
Using the "Constant", "Per-Hemisphere Constant", or "Gradient" environment models, the user can set solid colors to be used for the environment illumination.  

## Image Based Lighting  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/6_blenderseed_world_texture.png)  
Using the "Mirror Ball Map" or "Latitude-Longitude Map" models, the user can select a texture from the World texture slots for Image Based Lighting.  

![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/6_blenderseed_world_setting_texture.png)  
The texture must be an Image texture, with a PNG or EXR image loaded.  

**Radiance Multiplier:**  When Image Based Lighting is used, the image's contribution to the lighting is multiplied by the Radiance Multiplier.

## Physical Sun/Sky  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/6_blenderseed_sky.png)  
Physical sun and sky models can be used for environment lighting.  
Important properties:  
**Sun to export:**  A sun lamp must be present in the scene.  Use this selector to select which sun lamp will be exported with the sun/sky model.  
**Sky Model:**  Selector for sun/sky model. Supported models are Preetham et al., and Hosek-Wilkie.  
**Sun Theta Angle:** This property can be thought of as the rotation of the sun lamp around its local X axis.   
**Sun Phi Angle:**  This property can be thought of as the rotation of the sun lamp around the global Z axis.  
**Turbidity:**  Atmospheric haziness of the sky model.  
**Horizon Shift:** This property shifts the horizon relative to the world. Negative values move the horizon down; positive values move the horizon up.  
**Ground Albedo:** Contribution to the sky model of reflected light from the ground.