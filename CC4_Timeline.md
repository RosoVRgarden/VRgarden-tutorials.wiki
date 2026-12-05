# VRgarden tutorials: CC4 Unity Animation
# Applying animations 

We use the Reallusion Character Creator to make characters, [choose a character](https://rosovrgarden.github.io/vrgarden/VRgarden_Reallusion.html), dress them up and [export them to Unity](https://github.com/RosoVRgarden/VRgarden-tutorials/wiki/Character-Controller-4). In Unity, install the CC/iCloud Unity Tools 2.x.x and once your character is setup, import the VRgarden Animation folder (in the common folder) and choose an [animation](https://rosovrgarden.github.io/vrgarden/VRgarden_Animation_Clips.html).

<b>Part I - Create a Timeline</b></p>

1. Open the timeline tab (assets > create > timeline))

2. Select the CC4 character in the hierarchy then click **CREATE**, to automatically add a Director component and a Timeline Asset in your character. You will need to name it, usually name+Timeline is fine. 

3. In the timeline, click the + button and select animation track. Then drag the character from the hierarchy to the animation track. 

<p align="left"><img src="images/femalasian01.jpg" width=80%></p>

4. Import the VRgarden Animations folder from the common folder. 

5. Choose Tool > Animation > **Animation Browser** to select the animation you want. I currently have the following [animations packs](https://rosovrgarden.github.io/vrgarden/VRgarden_Animation_Clips.html): Kawai Animation, MC collection (MC Seated, MC Great and Talk and MC Idles) and cooking animations. See what you are looking for such as idle, walk, run, jump, turn, crawling, swimming, sit or sleep, ...

<p align="left"><img src="images/animation01.jpg" width="60%"></p> 

5. Drag the animation in the timeline.

6. Test the combination of animations by clicking the play button in the timeline. If two animations don't match, drag the last one on top of the first one and timeline will make it smoother.

<p align="left"><img src="images/femalasian07.png"></p>

7. When you play the clips, the character might not be in the right place. You will need to offset the position. You can do it manually by selecting the clip and changing the offset. 

<p align="left"><img src="images/femalasian04.png" width="40%"></p>

Or or you can use a tool that I have made to help you place the clips wherever you need it. The tool is in tool menu > animation. Select your character then select the **Timeline Asset tool**. Then choose if you want the offset to work on one clip or all the clips. 

<p align="left"><img src="images/femalasian05.png" width="40%"></p>

In the scene, use the orange circle to show you where you want the character then press **SHIFT** and click on the desired position to confirm the offset position. 

<p align="left"><img src="images/animation02.jpg" width="60%"></p>

## Other tools

Animations can be costly, it is wise to start and stop them only when you need them. Choose Tool > Animation and use the **Timeline Trigger Zone** to start the animation by having the VR triggering a collider. Once triggered, the timeline animation will play one or many times then freeze, it can also be used to start any type of animations or stop a timeline animation. 

<p align="left"><img src="images/animation03.jpg" width="60%"></p>

You can see the triggers in the scene by clicking on the Gizmo.

<p align="left"><img src="images/animation04.jpg" width="60%"></p>

If you want your character to walk, you can also add a spline so the character will follow the path during the animation. It has to be a walking type of animation. If you click create a path, it will create a straight path for testing. You can then change the path. Optionally, you can stop the walking when it bumps into something that has a collider (it does log bumps in the Console if necessary).

<p align="left"><img src="images/animation05.jpg" width="60%"></p>

