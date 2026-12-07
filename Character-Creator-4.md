# VRgarden tutorials: Making your character and exporting it to Unity.

## Part I - Getting started with Character Creator

1. [Getting started](https://www.youtube.com/watch?v=6U7gr-IVc6U&amp;list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE)

## Part II - Installing Unity Tools 2.x.x

1. [Getting started](https://www.youtube.com/watch?v=GcjTYAHNe2A)

2. Download [CC/iC Unity Tools 2.x.x](https://github.com/soupday/CCiC-Unity-Tools/archive/refs/tags/2.2.7.zip) - for Unity 2022.3 - 6000.6. Unzip it on your computer and put it in the **Common folder** on your desktop.

3. In Unity, go to Window > Package Manager, click on + and select Add package from disk. Find the folder in Common > CCiC-Unity-Tools and select the package.json file.

<p align="left"><img src="images/character01.jpg"/></p>

The installation will start and you will get a new menu in Unity called Reallusion.

<p align="left"><img src="images/character02.jpg"/></p>

## Part III Character Export

1. [Getting started Video](https://www.youtube.com/watch?v=EwdMSC8UjSY)

2. Once your character is ready and the Unity project is set up, you can export the character from CC4. Go to file > export > clothed character (I’m using Kevin as an example).

3. In the export dialogue, select **Unity 3D**, **Mesh and Motion**, **Current Animation (ALL)**, **Delete Hidden faces** and **enable Subdivision Meshes**.

see: [Character Creator 4 Export](https://manual.reallusion.com/CC_and_IC_Auto_Setup_Plugin/ENU/CC_and_iC_Auto_Setup/1.0/03_for_Unity/UI-Intro-in-CC-iC-Unity-Export-FBX.htm?Highlight=unity)

4. Next, find the files on your computer. You should have 4 folders/files: an fbx, an fbm and a json file, and a folder called textures. The fbm file is an FBX Material file. Import all the files to your assets in Unity. 

5. Go to the Reallusion menu and select import character. You will have a series of options for importing your character: Reflexive SSR eyes, Two Pass hair and Everything (under features) give the best quality. Then click build material.

6. You can then drag your character from the prefab folder to the scene (Kevin.prefab for example).

7. You can tweak the material in the inspector (normal on the skin, roughness, skin colour, hair colour, ...) or tweak the face movements by selecting the CC_Base_Body prefab under Kevin. In the inspector, they are under <i>Blendshape</i>. 

## Part IV Import Animations (or Motions)
Once the character is set up, you can use animations from CC4 or Unity's Asset Store, see the tutorial [[CC4_Timeline]] if you want Unity animations.

1. You can import multiple animations. Find the animation tab, right-click on one of the animations and select find file to locate them on your hard drive. Copy the entire file structure and go to the FBX export menu (see 1).</p>
2. Select Unity 3D and only Motion this time. Then go to Custom, click on the folder icon with an arrow and paste the file structure you have just copied. Select the animation(s) that you need and deselect First Frame in Bind Pose option.
3. As you import the [FBX in Unity](https://www.youtube.com/watch?v=tgirPjknAv4&amp;t=57s), you need to go to the Rig panel and select Humanoid, then choose Copy From Other Avatar (select Kevin). You can then select Kevin and see the motions.

## More tutorials

[Character Creator UI](https://www.youtube.com/watch?v=mhhRAfEPmvU&list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE&index=5)<br>
[Character model head and body](https://www.youtube.com/watch?v=nxXIC_OXUtQ&list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE&index=6)<br>
[Headshot 2.0](https://www.youtube.com/watch?v=CVLGXsJoosc&list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE&index=12)<br>
