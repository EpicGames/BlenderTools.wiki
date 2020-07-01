# FAQ

### How do you send a mesh from blender to unreal?
First make sure your mesh is under the ‘Mesh’ collection, then can do this by clicking in the Blender Header menu Pipeline > Export > Send to Unreal.


### How do you import bones with the correct scale from blender to unreal?
You need to ensure that before you add your bones to your scene, that your scene scale is 0.01.  Otherwise, scale up your existing objects and apply their transformations according to scene scale change. See the section in the documentation about scene scale for more information.

### I can I have multiple Unreal editors open at once?
Currently, no. 'Send to Unreal' connects to the first unreal editor process on your OS(which can be a little difficult to predict which it will connect  to, so that is why it is reccomended to only have one open unreal editor). There are plans to support this is the future though.