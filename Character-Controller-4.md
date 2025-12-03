# VRgarden tutorials: Making your character and exporting it to Unity.

## Part I - Getting started with Character Controller

[Getting started Video](https://www.youtube.com/watch?v=6U7gr-IVc6U&amp;list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE)

## Part II - Installing Unity Auto Setup

[Getting started Video](https://www.youtube.com/watch?v=GcjTYAHNe2A)

1. Get the CC Auto Setup. There should be a copy of the file in the common folder but if it’s not there or requires update you can install it yourself.

[CC Auto Setup](https://soupday.github.io/cc_unity_tools/installation.html)

2. Here is the direct link to the URP Latest Release:</p>
[cc_unity_tools_URP](https://github.com/soupday/cc_unity_tools_URP/releases/)

3. Select CC/iC Unity Tools **URP14 for Unity 2023.3** or **URP17 for Unity 6.000**. Click on Source Code to download the program. Unzip it on your computer and put it in the **Common folder** on your desktop (in RosoVRgarden) or somewhere where it will not move.

4. In Unity, go to Windows/Package manager and click on + and select add package from disk. Find the folder in Commun > cc_unity_tools_URP-X.x.x.URP14 and select the package.json file.

<p align="left"><img src="images/character01.jpg"/></p>

The installation will start and you will get a new menu called Reallusion.

<p align="left"><img src="images/character02.jpg"/></p>

## Part III Character Export

[Getting started Video](https://www.youtube.com/watch?v=EwdMSC8UjSY)

1. Once your character is ready and the Unity project is setup, you can export the character from CC4. Go to file > export > clothed character (I’m using Kevin as an example).

2. In the export dialogue, select **Unity 3D**, **Mesh and Motion**, **Current Animation (ALL)**, **Delete Hidden faces** and **enable Subdivision Meshes**.

3. Next, find the files on your computer. You should have 4 folders/files. An fbx, fbm and json file and a folder called textures. The fbm file is an FBX Material file. Import all the files to your assets in Unity. 

4. Go to the Reallusion menu and select import character. You will have series of option to import your character where Reflexive SSR eyes, Two Pass hair and Everything (under features) are the best quality. Then click build material.

5. You can then drag your character from the prefab folder to the scene (Kevin.prefab for example).

6. You can tweak the material in the inspector (normal on the skin, roughness, skin colour, hair colour, ...) or tweak the face movements by selecting the CC_Base_Body prefab under Kevin. In the inspector, they are under <i>Blendshape</i>. 

## Part IV Import Animations (or Motions)
Once the character is setup, you can use animations from CC4 or Unity's Asset Store, see the tutorial [[CC4_Timeline]] if you want Unity animations.<br>

1. You can import multiple animations. Find the animation tab, right click on one of the animation and select find file to locate them on your hard drive. Copy the entire file structure and go to FBX export menu (see 1).</p>
2. Select Unity 3D and only Motion this time. Then go to Custom, click on the folder icone with an arrow and paste the file structure you have just copied. Select the animation(s) that you need and deselect First Frame in Bind Pose option.
3. As you import the FBX in Unity, you need to go to the Rig panel and select Humanoid. import from other avatar and import from other avatar (select Kevin). you can select Kevin and see the motions.

<p class="p4"><span class="s1">(see <a href="https://www.youtube.com/watch?v=tgirPjknAv4&amp;t=57s"><span class="s2">https://www.youtube.com/watch?v=tgirPjknAv4&amp;t=57s</span></a>)</span></p>