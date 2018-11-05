1. [Naming](#naming) 
2. [Building an Interactive WebGL Build](#building-an-interactive-webgl-build)
3. [Building a Simulation TODO](#building-a-simulation-webgl-build)
4. [Building a controlled Elmer build TODO]

### Naming ###
Format: `house<house_number>_v<version_number>_<core><drawers><misc>`

`house_number`: the house number

`version_number`: the version built

`core`: 0/1 if core interactiveness is enabled = 1

`drawers`: 0/1 if drawer interactiveness is enabled = 1

`misc`: 0/1 if misc interactiveness is enabled = 1

### Building an Interactive WebGL Build ###

1. Make sure to have the WebGL package to build from Unity. If you do not have it, you can just install from the Unity Installer, just uncheck everything but the installation package you need. 

2. Settings for WebGL, File -> Build Settings -> In platforms, pick WebGL and switch to that platform then click `Player Settings`. Set all your settings to what is shown in the below screenshots.

#### Resolution and Presentation

![Resolution and Presentation](https://github.com/yoavartzi/unity3d/blob/master/wikipics/webgl_info/webgl_resolution_settings.PNG)

#### Other Settings 
![Other Settings](https://github.com/yoavartzi/unity3d/blob/master/wikipics/webgl_info/webgl_other_settings.PNG)

#### Publishing Settings 
![PUblishing Settings](https://github.com/yoavartzi/unity3d/blob/master/wikipics/webgl_info/webgl_publishing_settings.PNG)


3. Setting up the player- Make sure that `FPSController` is the __ONLY__ active Player Gameobject in the __Base Scene__ . Depending on what house # you want built, you will have to drag the associated scriptable object into the player. You can find the housesetup scriptable object in the folder `Scriptable Objects` -> `HouseSetups`
![houseSetup](https://github.com/yoavartzi/unity3d/blob/master/wikipics/webgl_info/webgl_important_information.PNG)

4. Building - First make sure that the Base scene is at the very top with the index 0, the order of the rooms afterward do not matter. Check off only the rooms you need for that particular house #. 
Example: Building a WebGL build for house 3
![house3 build settings](https://github.com/yoavartzi/unity3d/blob/master/wikipics/webgl_info/webgl_build_scenes.PNG)

... then you can just build. 🎉 

5. Required Functions. - in the index.html you will need `<script> function WebGLLoaded(){} </script>`. 

### Building a Simulation WebGL Build ###

Similar to building a WebGL Build, active `Bot Elmer 2.0` and follow the same instructions, it should be the same thing. 

