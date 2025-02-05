# VR recipe 2: XR Direct Interactor (Simple Hands)

After installing Unity, enabling the XR development, OpenXR, and installing XR Toolkit, we can finally start developping for VR. The first step is to use the hands for interaction. You have three solutions, the first is to interact directly with the objects using the **Direct Interactor**, the second is to focus on far interaction using the **Ray Interactor** and the third, specific to Unity 6, is the **Near-Far Interactor**. First, locate the hands inside the XR Origin > Camera Offset.

<p align="left"><img src="images/recipe2601.png" width=400></p>

Under &lt;XR Origin&gt;, you have the LeftHand which contains the XR Interaction Group, Haptic Impulse Player.

<p align="left"><img src="images/recipe2602.png"/></p>

For both hands, create a gameobject named **Near-Far Interactor** where you add following components: Near-Far Interactor, a Interaction Attach Controller, a Sphere Interaction Caster, a Curve Interaction Caster and a Simple Haptic Feedback. 

<p align="left"><img src="images/recipe2603.png" width=600></p>

<p align="left"><img src="images/recipe2604.png" width=500></p>

<p align="left"><img src="images/recipe2605.png" width=400></p>

<p align="left"><img src="images/recipe2606.png" width=400></p>

<p align="left"><img src="images/recipe2607.png" width=400></p>
