After selecting appleseed as the render engine, the Render tab of Blender's Properties window will refresh with an appleseed-specific render settings interface.  
   
# Render  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/3_blenderseed_render.png)  
**Display:** Use the Display selector to choose the UI layout for rendering.  Selecting "Appleseed Studio" will launch appleseed.studio, appleseed's graphical user interface.  Selecting any other display mode will use appleseed's command line renderer, appleseed.cli, to render the image.  The image will be loaded into the image editor as it renders.  
**Refresh Time:** When using a mode that renders with appleseed.cli, the Refresh Time slider will appear. The Refresh Time is the time in seconds between blenderseed's attempts to load the image into the image editor as the image is rendered.  
  
# Settings  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/3_blenderseed_render_settings.png)  
**Project Path:** Before rendering with appleseed, the Project Path must be set.  This is the directory where mesh files and configuration files will be written, so be sure to select a directory that has write permissions.   
**Image Format:** Format for saving the rendered image.  Only PNG and EXR are supported at the moment.  
**Export Geometry:**  Enable this to write mesh files to disk.  
* _All_ - Write all renderable geometry to disk for each frame rendered. This is necessary when exporting the scene for the first time; it may also be necessary to use when deformed, animated objects such as characters are being rendered.   
* _Partial_ - Write renderable geometry to disk _if the geometry has not already been written to disk._ This is useful when exporting new objects after the scene has already been exported.  
* _Selected_ - Write only renderable _selected geometry_ to disk.  This is useful for testing and re-rendering ( e.g., in cases where a few objects have been edited or modifiers have been added, and only those objects need to be exported again).  

**Export Hair:**  Hair particle systems ('Path' render type) will be exported as geometry.  For dense hair systems, the export times can be prohibitive.  (A note: this solution is temporary. appleseed does not support hair curve rendering at the moment; however, work is being done as part of a Google Summer of Code 2014 project that will bring hair curve rendering to appleseed)  
  
# Sampling  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/4_blenderseed_sampling.png)  
**Filter:** Selector for pixel filter type.  Options are "Gaussian", "Box", and "Mitchell".  
**Sampler:** Selector for pixel sampler type.  "Uniform" is default.  "Adaptive" enables adaptive sampling.  
**Passes:** Number of passes to refine the rendered image.  
**Tile Ordering:**  Selector for tile ordering while rendering. The default is "Hilbert".   

# Lighting  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/5_blenderseed_lighting.png)  
**Lighting Engine:** Selector for lighting engine type.  
* _Path Tracing:_ Full global illumination by unidirectional path tracing.  
* _Distribution Ray Tracer:_ Direct lighting-only ray tracing solution.    
* _SPPM:_ Full global illumination by stochastic progressive photon mapping.  
  
**Caustics:***  Caustics may be enabled when Path Tracing or SPPM are selected as the lighting engine.  
**Image Based Lighting:** Enable environment lighting contribution.   
**Direct Lighting:**  Disabling will disable direct lighting contribution of lights and mesh lights.  
**Max Bounces:**  Maximum number of ray bounces. A value of 0 indicates unlimited ray bounces.  
**Max Ray Intensity:**  Setting this value low will clamp ray intensity, reducing potential fireflies at the cost of accuracy.  
**Export Emitting Objects As Mesh Lights:**  Light-emitting materials are exported as mesh lights. Disabling this disables emissive materials.   
**Global Meshlight Energy Multiplier:**  A scene-wide multiplier for the emission level of emissive materials.  

# Motion Blur  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/5_blenderseed_motionblur.png)  
To enable rendering of motion blur, first enable the Motion Blur panel.  This is a toggle to enable/disable rendering of all modes of motion blur.  
**Object Motion Blur:**  Enable rendering of object transformation motion blur.  
**Deformation Motion Blur:**  Enable rendering of deformation motion blur.  
**Camera Motion Blur:**  Enable rendering of camera motion blur.  
**Shutter Open / Shutter Close:**  Shutter open / close times (relative to the start and end of the current frame) for calculation of motion blur.  Like real cameras, a smaller interval between the shutter open / close will capture less motion, and the effect of motion blur is reduced.  