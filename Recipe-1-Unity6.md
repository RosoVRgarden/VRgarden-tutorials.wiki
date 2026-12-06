# VR recipe 1: OpenXR Setup in Unity 6.0.

1. Launch Unity Hub and install the latest Unity 6000.2.10+ (LTS).</p>

<p align="left"><img src="images/recipe1601.png"/></p>

2. To start your project, choose a name, location and a render pipeline: at the moment Universal 3D (Universal Render Pipeline or URP) is the most efficient and the most compatible. The High Definition 3D (High Definition Render Pipeline or HDRP) works but is more complicated in terms of setup and is less compatible with assets.

<p align="left"><img src="images/recipe1602.png"/></p>

3. Go to the Window menu &gt; Package Manager, make sure that you are in the Unity Registry (Unity’s extensions) and type XR in the search window. You will need to install 3 things: XR Plugin Management, OpenXR and the XR Interaction Toolkit (XRI Toolkit). You will get some warnings about the input system; click YES and Unity will restart.

<p align="left"><img src="images/recipe1603.png"/></p>

4. In the Interaction Toolkit, make sure to import the **Starter Assets**. Once you install them, locate them in your project (Assets &gt; XR Interaction Toolkit &gt; 3.X.X &gt; Starter Assets). The image below uses version 3.0.7.

<p align="left"><img src="images/recipe1604.png"/></p>

5. To set up OpenXR, go to the Edit menu &gt; Project Settings. OpenXR is the system that handles VR and AR in Unity. In the XR Plug-in Management, select OpenXR, use Single Pass (more efficient) and add controller profiles. Click + and select <b>HTC Vive Controller</b> and + again to add the <b>Oculus Touch Controller</b> for dual compatibility across the systems.

<p align="left"><img src="images/recipe1605.png"/></p>

6. Have a look at the Hierarchy. The XR Origin is the main component of virtual reality. It is composed of the Camera Offset, the Locomotion and the XR Interaction Manager. The Capsule is an extra element that I use to trigger interaction with the ground.

<p align="left"><img src="images/recipe1606.png" width=400></p>

7. You can create this on your own by going to GameObject > XR and selecting XR Origin (VR). 

<p align="left"><img src="images/recipe1607.png" width=400></p>

8. The **XR Origin** has information about the height of the user (Tracking Origin Mode, though it can also be changed in the Camera Y Offset). It's also where you add a **Character Controller** so you can interact with the ground and walls (change the Radius to make yourself thinner, for example).
	
<p align="left"><img src="images/recipe1610.png" width=400></p>

9. The **XR Origin** also holds the **Input Action Manager**: click + then add the **XRI Default Input Action**. You can then click the Play button at the top of the Unity window and test if everything works.

<p align="left"><img src="images/recipe1609.png" width=400></p>

10. In order to add locomotion to your VR, create an empty object named **Locomotion** and add it into your XR Origin. You need to add two components: **Locomotion Mediator** and the **XR Body Transformer**. Make sure that the XR Body uses the Character Controller.

<p align="left"><img src="images/recipe1611.png" width=400></p>

11. In Locomotion, create a new game object called **Move** and add a **Dynamic Move Provider**. You can change the speed of your character (**Move Speed**) and change the input to **XRI Left Locomotion/Move** (Input Action) which means that the movement will be directed by the joystick on your controller (Oculus or HTC). If you have some hands, you can put them in the **Left/Right Controller Transform**. 

<p align="left"><img src="images/recipe1612.png"></p>
