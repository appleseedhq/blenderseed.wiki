The Object tab in Blender's Properties window includes two appleseed-specific elements. 

## Motion Blur  
To cut down on export time, motion blur is enabled on a per-object basis.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/7_blenderseed_object_panel.png)  
Enable motion blur, then select the type of motion blur to export:  
* _Object_ - Enable transformation motion blur on the object (for objects with object-level animation or physics simulations such as rigid bodies).  
* _Deformation_ - Enable deformation motion blur on the object (for animated characters deformed by modifiers such as armatures, lattices, etc., or for objects with softbody or cloth simulations)  

## Render Layers  
Objects (including lights) can be added to an existing render layer using the Render Layer panel.  See [Render Layers](https://github.com/appleseedhq/blenderseed/wiki/Render-Layers) for more details.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/22_blenderseed_object_layers.png)