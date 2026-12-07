# VRgarden tutorials: VR Builder

In the VRgarden, we have version 5 of the [VR Builder](https://assetstore.unity.com/packages/tools/game-toolkits/vr-builder-pro-toolkit-for-vr-creation-301706). You can also get the [free version](https://github.com/MindPort-GmbH/VR-Builder/releases). It is a Unity asset that allows you to easily prototype VR interaction for training or other industrial purposes. It can also be used creatively in order to reduce the amount of code necessary in your application. An example is picking up a key (a grabbable object), putting it in a keyhole and opening the door automatically. In this tutorial, you will learn the basics so you can use this tool and also decide whether it can do what you need.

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

# VR Builder — video tutorials (MindPort)

Videos from the [MindPort YouTube channel](https://www.youtube.com/@MindPort), the makers of [VR Builder](https://assetstore.unity.com/packages/tools/visual-scripting/vr-builder-pro-toolkit-for-vr-creation-301706). Ages are as of December 2026; older tutorials show earlier versions of VR Builder, so some menus may look different.

## Tutorials

### Getting started

| Video | Length | Posted |
|---|---|---|
| [Intro to VR Builder and VR App Development](https://www.youtube.com/watch?v=k8byXiyU_5U) | 4:51 | 5 years ago |
| [How to Make Objects Grabbable in VR & Place Them in the Right Position](https://www.youtube.com/watch?v=V1Lb3lPkmKs) | 4:33 | 4 years ago |

### Snap zones

| Video | Length | Posted |
|---|---|---|
| [How to Customize and Interact with Snapzones](https://www.youtube.com/watch?v=7pWDi05Osf8) | 3:45 | 4 years ago |
| [How to Snap Multiple Objects Into the Same Snapzone](https://www.youtube.com/watch?v=EUI3ymuvEG8) | 3:11 | 4 years ago |

### Movement and animation

| Video | Length | Posted |
|---|---|---|
| [How to teleport in VR using VR Builder](https://www.youtube.com/watch?v=FinBYWMzm1w) | 7:51 | 3 years ago |
| [How to use Unity's Animator with VR Builder](https://www.youtube.com/watch?v=vEBvg-6oNiQ) | 4:26 | 4 years ago |
| [Rotate Around Axis Behavior Tutorial](https://www.youtube.com/watch?v=hPrTJUEPH7w) | 4:22 | 4 years ago |
| [Create quick and easy animations for VR – Animations for VR Builder](https://www.youtube.com/watch?v=0wZG9VLPumY) | 1:20 | 4 years ago |

### Projects

| Video | Length | Posted |
|---|---|---|
| [How to create an Exploded View using VR Builder](https://www.youtube.com/watch?v=ZlTitWsRYIM) | 7:21 | 3 years ago |
| [How to create a barcode scanner to use with VR Builder](https://www.youtube.com/watch?v=F-_-2NVhQaM) | 19:29 | 4 years ago |
| [Community Contribution – Levers & Buttons for VR Builder (Nicolas Cabello)](https://www.youtube.com/watch?v=axIEIfzwDdM) | 3:44 | 2 years ago |

## Features and updates

| Video | Length | Posted |
|---|---|---|
| [AI Intent Recognition for VR Builder](https://www.youtube.com/watch?v=BWZFYW2cw4w) | 2:00 | 11 months ago |
| [VR Builder – Hand-Tracking Support Trailer](https://www.youtube.com/watch?v=XcDA4zFg_ZY) | 0:41 | 1 year ago |
| [New Major VR Builder Version v5 supporting Unity 6 and XRI 3.0](https://www.youtube.com/watch?v=WoXwb26_3aQ) | 1:55 | 1 year ago |
| [Digital Twins in VR with realvirtual.io and VR Builder](https://www.youtube.com/watch?v=xfLtPsPrnMo) | 1:33 | 3 years ago |
| [VRIF Integration Preview](https://www.youtube.com/watch?v=G_veqSk5j3E) | 1:19 | 4 years ago |
| [VR Builder – Create better VR content faster](https://www.youtube.com/watch?v=O3HwWrKAip8) | 1:58 | 3 years ago |
| [How to Create Better VR Content Faster](https://www.youtube.com/watch?v=OTWlnXoC_1A) | 1:47 | 5 years ago |

## Other videos

| Video | Length | Posted |
|---|---|---|
| [Deloitte Case Study](https://www.youtube.com/watch?v=CWYAvRssuug) | 0:44 | 2 years ago |
| [Unboxing HTC XR Elite](https://www.youtube.com/watch?v=NO1GAzEtolk) | 6:19 | 3 years ago |
| [Unboxing ThinkReality VRX from Lenovo](https://www.youtube.com/watch?v=aMylyvWTbO4) | 4:23 | 3 years ago |

