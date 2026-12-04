# VRgarden tutorials: CC4 Unity Animation
# Applying animations 

<b>Part I - Create a Timeline</b></p>

1. Open the timeline tab (assets > create > timeline))

2. Select the CC4 character in the hierarchy then click **CREATE**, to automatically add a Director component and a Timeline Asset in your character. You will need to name it, usually name+Timeline is fine. 

3. In the timeline, click the + button and select animation track. Then drag the character from the hierarchy to the animation track. 

<p align="left"><img src="images/femalasian01.jpg" width=80%></p>

4. Import animations from the package manager. I currently have 8 packs: Kawai Animation, Omni Animation - Core Locomotion, Synthi Animation, Amplify Animation Pack and AA Sleep Animations Package. The MC collection is a good starter: MC Seated, MC Great and Talk and MC Idles.

See what you are looking for such as idle, walk, run, jump, turn, crawling, swimming, sit or sleep, ... 

[choose a character](https://rosovrgarden.github.io/vrgarden/VRgarden_Reallusion.html) <br>
[choose an animation](https://rosovrgarden.github.io/vrgarden/VRgarden_Animation_Clips.html)

5. Once you have installed one or another such as AA sleep. Control click on the Inspector and add a tab with a new project window. 

<p align="left"><img src="images/femalasian02.png" width="40%" height="60%"></p>

6. In that tab, go to the Assets folder > AA_Sleep > Animation. Click on the triangle to access all the animations clips. Click and grab the animation clip and put it in the timeline. For example, add AA_sleep_on_back_to_left_idle then AA_sleep_on_left_loop for a while then AA_sleep_on_left_to_back to create an animation where the character sleeps from one side to the other side then back. 

<p align="left"><img src="images/femalasian03.png" width="40%" height="40%"></p>

7. Test the combination of animations by clicking the play button in the timeline. If two animations don't match, drag the last one on top of the first one and timeline will make it smoother.

<p align="left"><img src="images/femalasian07.png"></p>

8. When you play the clips, the character might not be in the right place. You will need to offset the position. You can do it manually by selecting the clip and changing the offset. 

<p align="left"><img src="images/femalasian04.png" width="40%" height="40%"></p>

Or or you can use a tool that I have made to help you place the clips wherever you need it. The tool is in the tool menu. You need to specify which character you are using, then where is the Timeline Asset (the name should be similar). Then choose if you want the offset to work on one clip or all the clips. 

<p align="left"><img src="images/femalasian05.png" width="40%" height="40%"></p>

In the scene, you then can use the orange circle to show you where you want the character, press **SHIFT** and click on the desired position to offset the position. 

<p align="left"><img src="images/femalasian06.png" width="40%" height="40%"></p>

Here is a link to the offset tool. Import in the asset and it will directly be installed in the Tool menu of Unity. 

https://github.com/RosoVRgarden/VRgarden_OpenXR22/blob/main/Assets/Scripts/TimelineOffsetEditor.cs

