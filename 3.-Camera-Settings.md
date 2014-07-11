blenderseed supports appleseed's camera models and properties.  

## Camera
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/24_blenderseed_camera.png)  
**Camera:** appleseed's camera models are supported:
  * _Thin Lens:_ Supports depth of field with polygonal bokeh.
  * _Pinhole:_ Perspective camera without depth of field effects.
  * _Spherical:_ Spherical camera model for rendering environment maps.  

The following properties are only visible when the selected camera model is Thin Lens:  
* **F-stop:** [F number](http://en.wikipedia.org/wiki/F-number) of the thin lens camera.
* **Focal distance:**  Slider for manually setting distance to the lens' focal point.
* **Target:** Alternatively, an object in the scene can be selected as the focal target to automatically calculate camera's focal distance.
* **Diaphragm Blades:** Number of camera diaphragm blades.  A value of 0 results in circular bokeh, while a value of 3 or higher results in polygonal bokeh (the number of bokeh edges being equal to the number of diaphragm blades).

Other settings, such as Limits, Focal Length / FOV, Sensor size, are taken directly from Blender's cameras.  
Note that Clipping and Shift currently have no effect.

