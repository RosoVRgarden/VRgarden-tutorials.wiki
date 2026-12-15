# Making your character in Character Creator 4 and exporting it to Unity.

## Character Export

1. [Getting started tutorial](https://www.youtube.com/watch?v=EwdMSC8UjSY)

2. Once your character is ready and the Unity project is set up, you can export the character from CC4. Go to file > export > clothed character.

3. In the export dialogue, select **Unity 3D**, **Mesh and Motion**, **Current Animation (ALL)**, **Delete Hidden faces** and **enable Subdivision Meshes**. [Unity Pipeline Export FBX](https://manual.reallusion.com/CC_and_IC_Auto_Setup_Plugin/ENU/CC_and_iC_Auto_Setup/1.0/03_for_Unity/UI-Intro-in-CC-iC-Unity-Export-FBX.htm?Highlight=unity)

4. Next, find the files on your computer. You should have 4 folders/files: **an fbx, an fbm and a json file, and a folder called textures**. An fbm file is an FBX Material file. Import all the files to your assets in Unity. 

## Character Import

1. [Getting started tutorial](https://www.youtube.com/watch?v=6U7gr-IVc6U&amp;list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE)

2. [Installing Unity Tools 2.x.x](https://www.youtube.com/watch?v=GcjTYAHNe2A)

3. In the **Common folder** of your computer, there should be a copy of [CC/iC Unity Tools 2.x.x](https://github.com/soupday/CCiC-Unity-Tools/archive/refs/tags/2.2.7.zip) to import characters in Unity 2022.3 - 6000.6. If it's not there, download it, unzip it and put it in the **Common folder**.

4. In Unity, go to Window > Package Manager, click on + and select Add package from disk. On the computer, find the folder called Common > CCiC-Unity-Tools and select the package.json file.

<p align="left"><img src="images/character01.jpg"/></p>

5. The installation will start and you will get a new menu in Unity called **Reallusion**. Open the Import Characters menu.

<p align="left"><img src="images/character02.jpg" width=30%></p>

6. In Unity, the easiest is to use our own **Character Creator Importer** (Tools). It takes you step by step from importing the character files from the computer, to building the character, helping you with the timeline, browsing animations and the placement of the character and animation in space. 

<p align="left"><img src="images/cci.jpg" width=50%></p>

7. Optional: in the re-building of the character, in the Reallusion menu, you also have a series of options for better importing your character such as reflexive SSR eyes, Two Pass hair and Everything to give the best quality (I normally skip those).

8. Optional: once you character is ready, you can tweak the material in the inspector (normal on the skin, roughness, skin colour, hair colour, ...) or tweak the face movements by selecting the CC_Base_Body prefab under Kevin. In the inspector, they are under _Blendshape_. 

## More tutorials

[Import Motion in Unity](https://www.youtube.com/watch?v=tgirPjknAv4&amp;t=57s)<br>
[Character Creator UI](https://www.youtube.com/watch?v=mhhRAfEPmvU&list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE&index=5)<br>
[Character model head and body](https://www.youtube.com/watch?v=nxXIC_OXUtQ&list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE&index=6)<br>
[Headshot 2.0](https://www.youtube.com/watch?v=CVLGXsJoosc&list=PLNV5zSFadPdkRZZ7WIkctjGd3HD1q8wgE&index=12)<br>
