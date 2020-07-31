# Scene Scale
### Video:
[![](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/videos/thumbnails/scene_scale.png?)](https://www.youtube.com/watch?v=K5zvUD695Y4&list=PLZlv_N0_O1gZfQaN9qXynWllL7bzX8H3t&index=2)

### Text:
When working with skeletal meshes in blender and sending them to unreal is very important that you understand how scene scale effects the export FBX file. To demonstrate this, I have this Cube that is parented to this armature.

![1](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/1.png)

Here, you can see that we have a unit scale of 1 for our scene scale. 

![2](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/2.png)

And if I send this to unreal, we can see that the scales on each bone is 1, and everything looks ok.

![3](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/3.png)

However, if we create control rig asset and add our skeletal mesh and we take a look at the bone scale now. You can see that we have a scale of 100 which is not what we want. 

![4](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/4.png)

Now if we change our scene scale in blender to 0.01. And scale up our object by 100 and apply the transforms to counter the scene scale change, we will end up with the same cube with the dimensions of 2 meters in blender.  This time when we export it and add it to our control rig we get bones with a scale of 1.

![5](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/5.png)

So it is very important that you ensure your scene scale is 0.01 when you are working with armatures in blender for Unreal Engine.  ‘Send to Unreal’ will even throw warnings if you put an armature in the rig collection to export when your scene scale is not 0.01. In the case where your armature does not have animation data you will see this warning:
“Your scene scale is 1.0, this can cause bone scaling issues in Unreal. It is recommended that your scene scale is 0.01!”

![6](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/6.png)

If you click ‘Ok’, it will set your scene scale to 0.01 and scale up each object in your scene proportionally to the scene scale change, and relative to the world center.

When your scene scale is not 0.01, and you rig has animation data on it you will see this warning:
“Your scene scale is 1.0, and your rig has keyed animation. Set your scene scale to 0.01 and fix your rig!”

![7](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/7.png)

In this case ‘Send to Unreal’ can not fix this for you. This is something that you will have to fix manually.  When there is keyed scale animation on the rig, modifying the scale can mess up the skeletal mesh. If your animation was imported from a FBX, a quick way to fix this issue is to delete the object from the scene, then set your scene scale to 0.01, and then reimport the FBX.  You should see now that the keyed scale is now one on the bones.

![8](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/8.png)

The best way to avoid this problem in the first place, is to ensure that your scene scale is always set to 0.01 before you start creating scale animation keyframes. ‘Send to Unreal’ can set this for you on each file load  with:

![9](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/scene_scale/9.png)

**Always use unreal scene scale:**

On a file load, sets Blender’s scene scale to 0.01 unit scale, and scales the camera clipping plane, and viewport grid accordingly.
 
In summary always use scene scale 0.01 when working with skeletal meshes in blender and unreal.
