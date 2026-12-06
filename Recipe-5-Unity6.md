# VR recipe 5: XR Ray Interactor (Chameleon Wall)

The <b>chameleon wall</b> tutorial shows you how to use the &lt;XR Ray Interactor&gt; to change a material from a distance (as a remote control). In the hierarchy, find the <b>chameleon wall</b>.

<p align="left"><img src="images/recipe401.jpg"/></p>

1. The chameleon wall is a 3D cube in the shape of a wall. You need to set a layer so only certain objects will interact using &lt;XR Ray&gt; Interaction. Click on the menu next to layer and select ‘Add Layer’. Then add a layer 8 and call it ‘direct xr’ and a layer 9 and call it ‘ray xr’.

<p align="left"><img src="images/recipe402.png"/></p>

2. The next step is to add an &lt;XR Grab Interactable&gt; on the wall so we can interact with it. Interaction doesn’t mean moving something; it can be static. To make it static, turn on the ‘Is Kinematic’ and turn off ‘Use Gravity’. Also, since it’s not moving, we can set the &lt;XR Grab Interactable&gt; Track Position, Rotation and Throw on Detach to off (0). Finally, add a &lt;Box Collider&gt;.

<p align="left"><img src="images/recipe403.png"/></p>

3. Since we use the right hand for direct interaction, we can use the left hand for &lt;XR Ray&gt; Interaction. The VR Ray is specific to VR as it allows you to interact with objects at a distance. In our case, we use it as a <b>remote control</b>, so we will turn off the Force Grab and Anchor Control. The <b>Raycast Mask</b> needs to be set to ‘ray xr’ to limit the objects we can use. The &lt;XR Ray Interactor&gt; also requires the &lt;Line Renderer&gt; and the &lt;XR Interactor Line Visual&gt; so you can see where you are aiming. 

<p align="left"><img src="images/recipe404.png"/></p>

4. Finally, in order to change the materials, go back to the chameleon wall, check the &lt;XR Grab Interactable&gt; and look for the On Select Entered event. Click on + then drop the chameleon wall object, then choose MeshRenderer then MeshRenderer.material and drop a material of your choice (DryWallPainted is from the URP example scene).

<p align="left"><img src="images/recipe405.png"/></p>

Then do the same for the On Select Exited event: click on + then drop the chameleon wall object, then choose MeshRenderer then MeshRenderer.material and drop a material of your choice (Stud_Mat is from the URP example scene).

Now you should be able to change the material of the wall by pointing the ‘laser’ towards the wall. If you want more interaction, like changing more materials, you will have to write your own code.
