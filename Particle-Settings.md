## Particles  
Object and Group particle systems are supported, and particle motion blur is supported as well.  There are, however, a few caveats to usage with motion blur at the moment:
* Multiple particle systems per object will render with errors when using motion blur ("Hair" or "Emitter" type systems).
* "Hair" type particle systems _rendered as object Groups_ will render with errors when using motion blur.  The error is not present when rendering particles as Objects only.

## Hair  
"Hair" type emitters rendered as Paths can be exported to geometry, to simulate fur or hair.  At the time of this writing, curve rendering is not supported by appleseed, but a 2014 GSoC project is in the process of bringing native hair curve rendering to appleseed.  
 
To export a hair system as geometry, first enable "Export Hair" in the Render panel (in the Render tab of Blender's Properties window).  
 
When a particle system exists on an object, the particle system type is "Hair", and the particle system render type is Path, a new panel appears in the Particles tab.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/23_blenderseed_particle_hair_settings.png)  
**Strand Shape:**  
* _Thick:_ Curves are rendered as tubes.  
* _Ribbon:_ Curves are rendered as flat ribbons.  

**Resolution:** The cylindrical resolution of curves. 0 should be sufficient in the vast majority of cases.
**Root:** Thickness of the root of the curve relative to the overall scaling.  
**Tip:** Thickness of the tip of the curve relative to the overall scaling.  
**Scaling:** Absolute overall thickness of the curve.  This value is in scene units.  Test renders are recommended to ensure the curves are the correct thickness before exporting a dense hair system.  

**A warning:** Dense hair meshes can lead to prohibitively long export times.  Also, increasing the Steps value in the Particle system's Render panel can increase export times.  

This is a hair system exported with default scene units, Steps value of 4, Ribbon curves, Root 1, Tip 0, Scaling 0.0035.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/hair.png)  