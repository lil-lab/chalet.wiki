This Wiki describes how to use the CHALET Version 0.1 release including builds and source code. 

# Working with the CHALET source code

CHALET is built on top of [Unity3D 5.4.1](https://unity3d.com/) which is a powerful and widely used game development platform. A personal version of Unity3D is provided for free on their website. We further used three Assets that contain objects (e.g., cups, stove, human) provided at the link below:

a) [Nekobolt Home Interior Pack V3](https://assetstore.unity.com/packages/3d/props/interior/complete-home-interior-pack-31049) available for ~ $30
     
b) [Model of a Man](https://assetstore.unity.com/packages/3d/characters/humanoids/man-in-a-suit-51662) available for free

c) [Model of a Woman](https://assetstore.unity.com/packages/3d/characters/humanoids/modern-female-professional-secretary-44429) available for free

These Assets were modified by us to make them interactive and usable. These changes include (but not limited to) adding colliders, modifying their meshes and adding scripts for interaction. Once you have purchased the Assets above from the Unity3D store, please send us a receipt of your purchase at *chalet-3d@googlegroups.com* and we will provide you with the modified Assets. These consists of two folders: Complete_Home_Interior_Pack and Humanoid Models which you will place inside the Assets folder. Please note that the Cornell University _does not own these Assets_ and we therefore request you to read and agree to the term and conditions for these Assets on their website. Cornell University is not liable for failure to abide by term and conditions for the use of these Assets or the Unity3D platform.

If you don't know how to use Unity3D platform then [this](https://docs.unity3d.com/Manual/index.html) is a good place to start. You can also ask questions on the [Unity3D forum](https://forum.unity.com/). Unity3D uses C# programming language and all the programming logic for CHALET is provided using these C# scripts. These can be found inside Assets/Scripts. If you are not familiar with C# then this is a [good place to learn](https://docs.microsoft.com/en-us/dotnet/csharp/quick-starts/).
 
# Working with the CHALET builds

CHALET builds come in three different types:

1) **WebGL Standalone:** These are WebGL builds provided for visualization or crowdsourcing using a browser (such as in Amazon Mechanical Turk (AMT)). Download the CHALET builds and place them inside /src/chalet. You can then view various houses using the test /src/webgl_standalone_test.html using Firefox. You will have to probably use a server to run the file using Google Chrome. Please make sure that your browser provides WebGL.

2) **WebGL Simulator:** Coming Soon

3) **Socket Client:** Coming Soon

# Working with the Text-To-Traj Crowdsourcing Platform

Coming Soon