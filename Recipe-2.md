# VR recipe 2: XR Direct Interactor (Simple Hands)

After installing Unity, enabling XR development and OpenXR, and installing the XR Toolkit, we can finally start using VR. The first step is to look at the hands for interaction. As a demo, I chose to have the right hand interact with objects directly (XR Direct Interactor) and the left hand to interact with objects at a distance (XR Ray Interactor).

Under &lt;XR Origin&gt;, you have the RightHand Controller. Remove the &lt;XR Interactor Line Visual&gt;, the &lt;Line Renderer&gt; and the &lt;XR Ray Interactor&gt; (in that order, or you will have some issues).

<p align="left"><img src="images/recipe201.png"/></p>

Then add &lt;XR Direct Interactor&gt; so you can interact with objects.

<p align="left"><img src="images/recipe202.png"/></p>

Next, you need to add a <b>sphere collider</b> in order to allow interaction with physical objects. Don’t forget to tick ‘Is Trigger’ so the collider will send a message every time it collides with another object that has a collider and a rigidbody.

<p align="left"><img src="images/recipe203.png"/></p>

In the &lt;XR Direct Interactor&gt;, you will find a series of options where you can create an audio or haptic event when you select or hover over an object. There are more complex options available where you can change the colour (the material) of an object without doing any programming.

<p align="left"><img src="images/recipe204.png"/></p>

The layer mask allows you to interact with certain objects and not others.

Hide Controller on Select is an important one, as the controller disappears when you select an object. Since selecting objects is not very precise, it allows you to hide the lack of precision when there is an interaction. However, since we have changed the Select and Activate actions, it will not work. In the future, we will write a script to make that feature work again. I will also show you how to make it object specific.
