appleseed materials can be created and edited via Blender's node editor.  Note that appleseed material nodes are unique to the blenderseed user interface, and are unrelated to Cycles or Blender Internal material nodes.

## Enabling Node Materials
In the Materials tab, under the Surface Shading panel, there are options and buttons for enabling material nodes.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/13_blenderseed_create_nodetree.png)  
To enable nodes for the current material, click the "Add appleseed Material Node Tree" button to create a new appleseed node tree.  Alternatively, simply select an existing node tree using the Node Tree selector.  

  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/14_blenderseed_nodematerial.png)  
**Node Tree:**  Selector for choosing an appleseed material node network to use with the current material.  
**Output Node:**  Selector for choosing the material output node of the node network. A node tree must have at least one material output node, and an output node must be selected for the material to render properly.  

## The blenderseed Node Editor  
When appleseed is the selected render engine, Blender's Node Editor interface is modified slightly.  A button appears next to the Compositing and Texture node tree buttons; this button enables the display of appleseed node trees.  Click it to begin working with appleseed material nodes.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/15_blenderseed_node_editor.png)  

  
Select an existing appleseed material node tree, or create a new node tree using the "New" button.  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/16_blenderseed_select_nodetree.png)  


## Working With Material Nodes  
Begin by adding a Material Output node (if one does not already exist).  A Material Output node is required for each material using nodes to export the material correctly.  Use the Node Editor's "Add" menu to add nodes (use the hotkey Shift+A to display the menu).  
* _Add > Output > appleseed Material_  
  
![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/17_blenderseed_add_nodes.png)  

blenderseed implements appleseed's [BSDF](http://en.wikipedia.org/wiki/Bidirectional_scattering_distribution_function) layering system.  Add BSDF nodes and connect them together using the BSDF Blend node to achieve the desired shading effects.  
* _Add > BSDF > (BSDF node)_  

Textures can be added to the material using Image Texture nodes.   
* _Add > Texture > Image Texture_  
* Image Texture nodes also include dropdown selectors for the color space of the image, as well as for the UV mapping behavior.  
* An image texture node's output can be plugged directly into just about any socket on any node.  The exceptions are  
  * BSDF sockets on BSDF Blend node or Material Output node (these only accept BSDF nodes)
  * Normal socket on Material Output node (it only accepts a Normal / Bump node)


Normal / bump mapping is added to the material by connecting an Image Texture node to a Normal / Bump node.  The Normal / Bump node is then connected to the Normal socket of the Material Output node.  
* _Add > Texture > Normal / Bump_  
* Use the "Normal Map" check box to enable using the map as a normal map
* Use the "Amplitude" slider to edit the influence of a bump map (has no effect for normal maps)

As the appleseed Node Tree is edited, the material's Preview panel will continue to render previews of the material.  

![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/18_blenderseed_nod_material.png)  
A note: generally, the material preview is only updated when a property such as a numeric slider, check box, dropdown selector, color, etc., is changed. _Disconnecting and connecting nodes has no effect on the material preview._  To update the material preview after disconnecting or connecting a node, simply click one of these types of properties.  
  
  
**A warning:** Re-using node trees for multiple materials generates errors at the moment.  Simply use the same material instead of re-using the node tree, or copy / paste the nodes from an existing node tree into a new node tree.  