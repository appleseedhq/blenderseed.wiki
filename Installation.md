## Download
Download the .zip file of the latest release for your platform from the [releases page](https://github.com/appleseedhq/blenderseed/releases).  Note that only 64-bit OSes are supported by the official releases (as this is also the case with official appleseed releases).  The build of Blender supported by the addon releases is 2.71. Earlier versions of Blender are not compatible.

## Install
From within Blender, open the User Preferences (usual hotkey is Ctrl+Alt+U) and navigate to the Addons tab.  Click the button that says "Install From File".  Using the file dialog, select the .zip file you downloaded, and click "Install From File..."
  
### Alternative manual installation
Extract the _blenderseed_ folder from the .zip file.  Move or copy the _blenderseed_ folder to your Blender installation's /scripts/addons directory.  The addon relies on being able to find the _blenderseed_ folder in one of a few conspicuous places, so be sure to install the folder under "addons" or "addons_contrib".  

Note: The addon depends on the folder being named correctly as "blenderseed".

## Usage
If the addon was installed successfully, you will see it among your addons under the "Render" category.  Enable the addon, and click the small triangle to the left of the words "Render: appleseed".  You will see a text field with a file path selector next to the words "Appleseed binary directory".  Use the file path selector to point the addon to your appleseed installation's /bin directory (the directory containing appleseed.cli.exe and appleseed.studio.exe).  

![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/1_blenderseed_user_preferences.png)

Save your user preferences.  

Select "appleseed" from the render dropdown selector.

![](https://dl.dropboxusercontent.com/u/28450367/blenderseed_screens/2_blenderseed_render_dropdown.png)