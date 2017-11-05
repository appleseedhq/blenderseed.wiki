blenderseed supports material creation and editing via the Material tab of the Properties window as well as in the Node Editor.  

## Material Preview  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/8_blenderseed_material_panel.png)  
The preview panel of the Material tab displays the rendered material preview.  Like Blender Internal's preview panel, a list of preview render types appears to the right of the material preview. Use these to select various models for previewing materials and textures.  
**Preview Quality:**  The quality of the material preview render.  Higher values will result in a more detailed material preview, though the preview will take longer to refresh.  

## BSDF Layers  
### Creating Layers
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/9_blenderseed_BSDF_layers.png)  
blenderseed supports appleseed's per-material BSDF layering system.  
**Add Layer:**  Create a new BSDF layer.  
**Remove Layer:** Remove the currently selected BSDF layer.  
appleseed's BSDFs include:  
* Ashikhmin-Shirley
* Diffuse BTDF (translucence)
* Kelemen
* Lambertian
* Microfacet
* Oren-Nayar 
* Specular BRDF (mirror)
* Specular BTDF (refraction)  

### Working With Layers
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/10_blenderseed_BSDF_layers.png)  
**BSDF Name:** The BSDF layer can be given a descriptive name for organization.  
**BSDF Model:** The BSDF layer can be assigned any one of the supported BSDF types.  
The BSDF's specific parameters will appear under **BSDF Layer Settings**.  
**Layer Weight:**   Each BSDF has a layer weight slider.  Use this to mix the BSDF layer with the other BSDF layers.  A texture can also be used to influence the layer weight, masking the BSDF.

## Adding Textures  
Blender's Texture tab can be used to add Image textures.  The workflow is similar to that of Blender Internal.   
1. Create a texture in a texture slot.  
2. Set the Type to "Image or Movie".  
3. Select the image to be used.  

![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/19_blenderseed_adding_textures.png)  


## Using Textures  
Since textures are created per-material this way, they can be easily re-used for any texturable property associated with the material: various BSDF layer parameters, material bump or alpha mapping, or emission properties.   
1. Click any "Use Texture" box.  
2. Select the texture from the dropdown (only those textures in the material's texture slots will be displayed).  
3. Set the image texture's color space, if necessary.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/20_blenderseed_use_texture.png)

## Material Bump / Alpha  
_Bump and alpha mapping are applied to the whole material_.  Any textures associated with the material can be used for bump or alpha mapping.  
1. Click the "Use Bump Texture" box.  
2. If a normal map is used, click the "Normal Map" box as well.  
3. Select the texture.  
4. Set the **Bump Amplitude**.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/12_blenderseed_bump_alpha.png)