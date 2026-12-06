We use the Reallusion Character Creator to make characters, [choose a character](https://rosovrgarden.github.io/vrgarden/VRgarden_Reallusion.html), dress them up and [export them to Unity](https://github.com/RosoVRgarden/VRgarden-tutorials/wiki/Character-Controller-4). In Unity, install the [Reallusion Unity tools](https://github.com/soupday/CCiC-Unity-Tools/releases/tag/2.2.7) and add an [animation](https://rosovrgarden.github.io/vrgarden/VRgarden_Animation_Clips.html) by creating a timeline. 

1. Import the VRgarden Animations folder from the common folder to be able to choose an animation. 
2. Choose Tool > Animation > **Animation Browser** to select the animation you want
3. Drag the animation into the timeline.
4. Choose Tool > Animation and use the **Timeline Clip Offset** tool to place the character and the animation where you need them
5. Choose Tool > Animation and use the **Timeline Trigger Zone** to start the animation when you trigger a collider of your choice. Once triggered, the animation will play once or several times in a loop, then freeze. If you want your character to walk, you can also add a spline so the character will follow the spline during the animation. 