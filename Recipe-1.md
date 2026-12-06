# VR recipe 1: OpenXR Setup in Unity 2022.3+ (using Input Action)

1. Launch Unity Hub and install the latest Unity 2022.3+ (LTS).</p>

2. To start your project, choose a name, location and a render pipeline: at the moment Universal Render Pipeline (URP) is the most efficient and the most compatible. The High Definition pipeline (HDRP) works but is more complicated in terms of setup and most plugins do not work with it.

<p align="left"><img src="images/recipe101.png"/></p>

3. Go to the Window menu &gt; Package Manager, make sure that you are in the Unity Registry (Unity’s extensions) and type XR in the search window. You will need to install 3 things: XR Plugin Management, OpenXR and the XR Interaction Toolkit (XRI Toolkit).

<p align="left"><img src="images/recipe102.png"/></p>

You will get some warnings about the input system; click YES and Unity will restart.

4. In the Interaction Toolkit, make sure to import the Starter Assets (inside Samples).

<p align="left"><img src="images/recipe103.png"/></p>

Once you install them, locate them (Assets &gt; XR Interaction Toolkit &gt; 2.X.X &gt; Starter Assets). The image below uses version 2.5.1 (for version 3.0 and above, see Unity 6).

<p align="left"><img src="images/recipe104.jpg"/></p>

5. To set up OpenXR, go to the Edit menu &gt; Project Settings. OpenXR is the system that handles VR and AR in Unity. In the XR Plug-in Management, select OpenXR, use Single Pass (more efficient) and add controller profiles. Click + and select <b>HTC Vive Controller</b> and + again to add the <b>Oculus Touch Controller</b> for dual compatibility across the systems.

<p align="left"><img src="images/recipe105.png"/></p>

6. Select one of the controllers (the right controller, for example), then, in the inspector, click on the preset button (on top, next to the question mark) and click on XRI Default Right Controller.

<p align="left"><img src="images/recipe106.jpg"/></p>

7. You are almost there. Go to the GameObject menu, select XR and XR Origin (VR).

<p align="left"><img src="images/recipe108.jpg"/></p>

8. One more thing: select the XR Origin (XR Rig) in the hierarchy, find the Input Action Manager, click + then add the XRI Default Input Action (only one choice). You can then click the Play button at the top of the Unity window and test if everything works.

<p align="left"><img src="images/recipe107.jpg"/></p>

9. In order to add locomotion to your VR, select the XR Origin in the hierarchy and add the following: <b>Locomotion System</b>, <b>Continuous Move Provider (Action-based), Character Controller Driver</b> and <b>Character Controller</b> by clicking on the Add Component button.
	
<p align="left"><img src="images/recipe109.jpg"/></p>

10. In the <b>Continuous Move Provider (Action-based)</b>, under Right Hand Move Action, click Use Reference and select XRI RightHand Locomotion/Move (Input Action Reference). Note: Alternatively, you can click +, add binding, click &lt;No Binding&gt;, type ‘Primary’ and select Primary2DAxis [Any]. Both solutions lead to the same result. Select Gravity Application mode ‘Immediately’ so the gravity is applied from the beginning.

<p align="left"><img src="images/recipe110.png"/></p>

11. Finally, add a sphere under each controller (parenting) so you can see your hands. Make sure to reset their positions or your hands might feel they are in the wrong place (offset or too far).

<p align="left">
<img src="images/recipe112.jpg"/>
<img src="images/recipe113.jpg"/>
<img src="images/recipe114.jpg"/></p>

12. For your reference, here are the names of the buttons for the Vive and the Oculus.

<p align="left"><img src="images/recipe115.png"/></p>
