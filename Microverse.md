# VRgarden tutorials: Microverse Terrain Generator

[Microverse](https://assetstore.unity.com/packages/tools/terrain/microverse-core-collection-232976) is a flexible tool that makes it easy to create good-looking terrain with roads, textures and ready-to-use biomes (trees, plants, etc.). It does what Unity Terrain does, but faster and better, as the result is real time. There is no preview or baking: every change happens as you make it, directly in the scene. After finishing this, I recommend checking the following tutorials: [[MV Stamps]], [[MV SplinePath]] and [[MV Filter]].

1. The essence of the package is in the [**Microverse - Core**](https://rosovrgarden.github.io/vrgarden/VRgarden_World_Building.html) collection</br>
- You start building your world with ready-made landscapes, called [**stamps**](https://rosovrgarden.github.io/vrgarden/VRgarden_Stamping.html). You will find Meadows, Desert and Dunes, Rugged Rocks, Canyons, Terraced Cliffs, Craters & Volcanoes, Alpine Mountains, Valleys,... Search for **StampIt** in the package manager</br>
- Add more textures, plants and trees by installing other packages, such as Tropical Forest Pack, Mountain Trees – Dynamic Nature and other [compatible assets](https://rosovrgarden.github.io/vrgarden/VRgarden_World_Building.html). To do this, you first need to install [Biomes and Presets 5](https://assetstore.unity.com/packages/tools/terrain/biomes-and-presets-5-for-microverse-342292). Once you have installed a package, don’t forget to also install the URP materials included with it, so that the materials are compatible with Unity 6, including 6.3.<br>
- Microverse also has its own roads and rails system: [Microverse - roads](https://assetstore.unity.com/packages/tools/terrain/microverse-roads-208590?srsltid=AYCX9vKSCam-R6n5Bn-IL3OdkevOP94D_Ho4MoBkpSPdqZoTUvtV0m0V)</p>

<p align="left"><img src="images/mivroverse01.jpg"/></p>

2. The first step is to open the Content Browser in the Unity Window&gt;Microverse menu. Attach the window next to Project and Console. You can either follow the tabs in order (1. height for the stamps, 2. texture, 3. vegetation) or select a stamp and then a biome that organises nature beautifully.

<p align="left"><img src="images/mivroverse02.jpg"/>
	<img src="images/mivroverse03.jpg"/></p>

3. To get started, create a **Microverse with Terrain** (GameObject>Microverse).</br>

<p align="left"><img src="images/mivroverse04.jpg"/></p>

4. Drag some content from the heightmaps (the stamps) and place them with the transform tool and scale them to your taste. For example, use the Rugged Rocks, position 500 0 500 and scale 1000 - 120 - 1000. Then play with the other settings such as remap, power, inverse, erosion, ...</p>

<p align="left"><img src="images/mivroverse05.jpg"/></p>

5. Then add some textures (2), which can apply to the whole terrain or to specific areas; choose a range.</p>

6. Then add vegetation. You can start with grass, which can use the scale tool for a quick selection but also has many tools to arrange it smartly around trees or according to the slope. The vegetation also includes some trees and rocks.

7. An important tool to notice is the placement tool. The first is an easy drag and drop into the scene. The second is a spline (a curved line) that allows you to place trees (for example) following that line. The third is an area line to concentrate your vegetation in a specific area that you will draw. The fourth is about creating a path using the spline tool.</p>

<p align="left"><img src="images/mivroverse06.jpg"/></p>

8. The objects in the basic module (such as houses) and the audio (just birds) can be ignored.</p>

9. Roads are easy to set up. I recommend checking the specific tutorial that I have made about [[roads]], specifically the second part that is dedicated to Microverse Roads.</p>

10. The Global setting gives you a series of lighting options from sunrise to sunset. It helps a lot with the lighting of the scene.</p>

11. [Genesis Pro Asset](https://assetstore.unity.com/packages/tools/terrain/genesis-pro-for-microverse-384942) is a set of scripts that brings many bridges between other plugins and MicroVerse. For example,  with RAM3, a [[Water]] extension to make rivers and lakes, you can create a spline then use the Sync Ram Spline (Script) to modify the terrain directly. Check the [Genesis + RAM3](https://www.youtube.com/watch?v=INl6p1uANEY&themeRefresh=1) video. 

12. There are some advanced modules that allow you to create worlds faster. For example, [Biomes Factory](https://www.youtube.com/watch?v=LYiZCZY4NzY&t=34s) is a recent release that lets you make your own biomes from an existing place that you have bought and/or made.</p>

## Smoother terrain

If you want to smooth a terrain, the most efficient way is to use the mipmap bias of the MicroVerse height stamp.

1. In the Hierarchy, select the height stamp and click the stamp's heightmap name (Meadows 30, for example).

<p align="left"><img src="images/mipmap1.jpg" width=50% /></p> 

2. This highlights the heightmap texture in the Project window (it appears red).

<p align="left"><img src="images/mipmap2.jpg" width=50% /></p> 

3. In the Inspector, tick Generate Mipmaps and click Apply.

<p align="left"><img src="images/mipmap3.jpg" width=50% /></p> 

4. Select the height stamp again and move the Mip Bias slider to make the terrain smoother.

<p align="left"><img src="images/mipmap4.jpg" width=50% /><p align="left"><img src="images/mipmap5.jpg" width=50%/></p> 


## More
I recommend watching the tutorials; there are a lot of details that are not covered here.<br>
[Quick intro](https://www.youtube.com/shorts/5hKpJGFG1nE)<br>
[Basic](https://www.youtube.com/watch?v=MoUk0R9XM_w&amp;t=371s)<br>
[Filter system](https://www.youtube.com/watch?v=J1a2JIKKhqI): Falloff, Noise, and Filters systems<br>
[Version 1.5](https://www.youtube.com/watch?v=dVE0DOGrmhg&amp;t=2s)<br>
[Genesis for MicroVerse](https://www.youtube.com/watch?v=oHfhpPqlc2o)<br>
[Genesis Pro](https://www.youtube.com/watch?v=Ts0wYdK97qM)
