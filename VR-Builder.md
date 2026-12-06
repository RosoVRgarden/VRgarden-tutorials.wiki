# VRgarden tutorials: VR Builder

In the VRgarden, we have version 4 of the VR Builder for Unity 2022. To use it with Unity 6, you can either buy your own version [VR Builder](https://assetstore.unity.com/packages/tools/game-toolkits/vr-builder-pro-toolkit-for-vr-creation-301706) or get the [free version](https://github.com/MindPort-GmbH/VR-Builder/releases). It is a Unity asset that allows you to easily prototype VR interaction for training or other industrial purposes. It can also be used creatively in order to reduce the amount of code necessary in your application. An example is picking up a key (a grabbable object), putting it in a keyhole and opening the door automatically. In this tutorial, you will learn the basics so you can use this tool and also decide whether it can do what you need.

1. First, install VR Builder from the package manager:

<p align="left"><img src="images/builder01.jpg"/></p>

2. Once installed, VR Builder can help you set up your project and then your scene. Remember that you are using OpenXR. You can do it at the beginning and then open the demo to look at the various possibilities that the package offers. To find the menu again, go to Tools &gt; Project Setup Wizard.

3. After looking at the demo, you can set up your own scene using Tools &gt; Scene Setup Wizard. The default parameters are fine, so click on the Finish button. Then, in the Process Editor, right-click and select New &gt; Step. Select the step in the editor and choose Behaviors / Transitions / Unlocked Objects. Have a look at the possibilities:

**Behaviors**

| Category | Options |
| -------- | ------- |
| Animation | **Move Object**, Scale Object |
| Environment | Disable Component, Disable Objects, Enable Component, Enable Objects, Start Particle, Stop Particle, Unsnap Object |
| Guidance | **Highlight Object**, **Play Audio File**, Play Text-to-Speech, Spawn Confetti |
| State and Data (optional) | Set Value / Trigger ... |
| Utility | Behaviors Sequence, **Delay**, Set Parent |

**Transitions**

| Category | Options |
| -------- | ------- |
| Environment | Move Object in Collider, Object Nearby |
| Interaction | **Grab Object**, Release Object, **Snap Object**, Touch Object, Use Object |
| State and Data (optional) | Check / Compare |
| Utility | Timeout |
| VR User | Teleport |

4. The most important are the Transitions. In the example above, grabbing a key is an Interaction &gt; Grab Object transition. You can then drag the model of your key from the hierarchy into the menu. If the key isn’t grabbable yet, you can add the component using **Fix it**.

<p align="left"><img src="images/builder02.jpg"/></p>

5. The next step is to create the area where the key will need to be brought. It’s also a transition, this time a Snap Object transition where you have the object (the Key) and a place to snap it (Snap Zone). You can create a Snap Zone by selecting the object in the hierarchy and creating a Snap Zone. You can then move the Snap Zone where you need it (the keyhole in this situation).

<p align="left"><img src="images/builder03.jpg"/></p>
<p align="left"><img src="images/builder04.jpg"/></p>

6. To open a door, use a behavior: choose Animation &gt; Move Object. In order to move the object, drag the object into the object field and create an empty object with the transform that carries the value of rotation. Then add the time of the animation (2 s).

<p align="left"><img src="images/builder05.jpg"/></p>

7. There could be other objects in the room to grab. If the user makes a mistake, you can tell them by creating an alternative path.

<p align="left"><img src="images/builder06.jpg"/></p>

Making a mistake can trigger an audio message and highlight the correct object (very training-style; not recommended).

<p align="left"><img src="images/builder07.jpg"/></p>

<p align="left"><img src="images/builder08.jpg"/></p>

8. It doesn’t end with one task: you can set up other tasks after this one is finished by creating a new chapter (left) and linking the end of the task to that new chapter (process editor).

<p align="left"><img src="images/builder09.jpg"/></p>

<p align="left"><img src="images/builder10.jpg"/></p>

9. User manual: [VR Builder documentation](https://mindport-gmbh.github.io/VR-Builder-Documentation/articles/pro/animations/animate-transform-behavior.html)
