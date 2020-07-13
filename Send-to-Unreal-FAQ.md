# FAQ

### How do you send a mesh from blender to unreal?
First make sure your mesh is under the ‘Mesh’ collection, then can do this by clicking in the Blender header menu Pipeline > Export > Send to Unreal.


### How do you import bones with the correct scale from blender to unreal?
You need to ensure that before you add your bones to your scene, that your scene scale is 0.01.  Otherwise, scale up your existing objects and apply their transformations according to scene scale change. See the section in the documentation about scene scale for more information.

### Can I have multiple Unreal editors open at once and use 'Send to Unreal'?
Currently, no. 'Send to Unreal' connects to the first Unreal editor process on your OS. So there isn't a good way of specifying which Unreal editor instance to connect to at the moment. There are plans to support this is the future though.