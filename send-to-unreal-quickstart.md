# Quickstart
### Video:
Quickstart Video

### Text:
This quick start guide will help you get up and running with the Send to Unreal addon.

First thing you need to do is open Blender. You need to install the add on. Go to Edit > Preferences then to addons. Click ‘install’. 
![1](https://blender-tools-documentation.s3.amazonaws.com/send-to-unreal/images/quickstart/1.png)

Go to the location where you have your addon on disk and install the zip file. Once installed. Go ahead and activate it. 


You'll notice when you activate it. This pipeline menu gets built. 


Also, as soon as you interact with the scene, you will see that these collections get created. These collections are important for sending objects over to Unreal. 


Next thing you want to do is configure your Unreal project. So open up on Unreal and create a new project. Once your project is open, go to Edit >Plugins. 


Search for the Python Editor Script Plugin and enable it. Then search for the Editor Scripting Utilities Plugin and enable it. 


Once you have enabled the plugins, you'll be prompted to restart the editor. Go ahead and restart. Once you've restarted, go to Edit > Project Settings. 


Search for ‘python’ and then enable remote execution. Now Send to Unreal will work with your new Unreal project. 


Another thing I like to do is go to Edit > Editor Preferences.


Search for ‘CPU’, then under Editor Performance disable ‘Use Less CPU when in Background’.  That way unreal continues to update even when it is not the active application. Now the Blender and Unreal UI will update at the same time and you will see your changes update without having to click on Unreal.


A simple test we can do in Blender to make sure this is working is move our cube to our mesh collection. 


Click Pipeline>Export>Send to Unreal. 


NOTE: on windows, if you see this security alert, go ahead and allow Blender access across your private network. 


You should now see the cube in unreal under untitled category > untitled asset > Cube.


As you can see, Send to Unreal is now working!
