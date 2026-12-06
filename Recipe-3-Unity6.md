# VR recipe 3: Grab Interactable (Sonic Cylinder)

The sonic cylinder is an object that has physical properties (Rigidbody) and that plays a sound if you select it with your VR hands. Find the <b>sonic cylinder</b> in the hierarchy:

<p align="left"><img src="images/recipe3605.png" width=400></p>

1. Create a 3D game object (a cylinder) then add an &lt;XR Grab Interactable&gt; component to get started. It should automatically install a &lt;Rigidbody&gt;. You can choose to have gravity (to fall) or be kinematic (to stay in the air). Make sure that there is a collider attached to your object (there should be one installed automatically). Test it in VR: your object should now have physical properties.<BR><BR>You need three things: <b>Collider (skin)</b> + <b>Rigidbody (physics gravity)</b> + <b>XR Grab Interactable</b></p>

<p align="left"><img src="images/recipe3604.png"/></p>
<p align="left"><img src="images/recipe3601.png"/></p>
<p align="left"><img src="images/recipe3602.png"/></p>

2. The sound. Add an &lt;Audio Source&gt; component, then import an <i>AudioClip</i> into your assets (I recommend sounddogs.com for reasonably priced professional sounds). Drag the sound from the assets to the <i>AudioClip</i> (example: parasite). Make sure that <i>Play on Awake</i> is off.

<p align="left"><img src="images/recipe3607.png"/></p>

3. Go back to the &lt;XR Grab Interactable&gt; component and look for the <i>Interactable Events</i>. You can choose when the trigger will start an event. I have chosen On Select Entered, which is when you press the <i>trigger </i>on the controller. Click + then drag the <b>sonic cylinder </b>from the hierarchy to where the sonic cylinder is. Then click next to Runtime Only and select <b>AudioSource &gt; Play()</b>. When you stop selecting (stop pressing the <i>trigger), </i>your event is the On Select Exited. Click next to Runtime Only and select AudioSource &gt; Stop() or Pause() if you want to be able to resume where you stopped.

<p align="left"><img src="images/recipe3603.png"/></p>

4. Additionally, if you want to change the scale of the object while it is being interacted with, you can do so using the **XR General Grab Transformer**.

<p align="left"><img src="images/recipe3606.png"/></p>

5. Exercise: Add other events such as a Mesh renderer to change the colour of the material as you enter and exit the Select event.

6. More: Check the XR Grab Interactable page on the Unity Manual: <a href="https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/xr-grab-interactable.html"><span class="s2">https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@2.5/manual/xr-grab-interactable.html</span></a></span>