# VRgarden tutorials: Realistic Lighting (Archviz 6)

This tutorial is based on Sykoo's tutorial called [Realistic Lighting](https://www.youtube.com/watch?v=zmF29YGEMUU) that uses Archviz 6. You can download most of the Archviz scenes from the package manager. The tutorial explains the use of reflection probes to get better results from windows and metallic objects in general. 

<p align="left"><img src="images/realight01.jpg"></p>

1. A useful tip is to start from scratch so you can understand the influence of each light and how they interact with one another. Begin by removing (or turning off) all lighting, including the directional light and any environmental lighting such as the skybox.

2. Light Setting > Start with the directional light. Play with the rotations X/Y: **rotating around X tilts the sun up/down** and **rotating around Y rotates it east/west**. 

<p align="left"><img src="images/realight02.jpg" width = 50%></p>

3. Go to Window > Rendering > Lighting to add the Lighting tab next to the inspector. 

<p align="left"><img src="images/realight03.jpg" width = 50%></p>

In the Environment tab, change the Environment Lighting to Color and Environment Reflections to Skybox or leave them both on Skybox, and see the impact of each.

<p align="left"><img src="images/realight04.jpg"width = 50%></p>

4. Make the objects static; you can specifically choose Contribute GI to contribute to the Global Illumination.

<p align="left"><img src="images/realight05.jpg" width = 50%></p>

5. In the Scene tab, turn on the **Realtime Global Illumination** and click generate lighting (alternatively, you can use Bake Global Illumination to have better results but it takes more time).

<p align="left"><img src="images/realight06.jpg"width = 50% ></p>

<p align="left"><img src="images/realight07.jpg" width = 50%></p>

6. If you have windows or reflective objects (metal), add some **reflection probes** to improve the reflections on these objects. Make sure they are set to realtime (or bake if you use bake instead). Place them close to these objects.

<p align="left"><img src="images/realight08.jpg" width = 50%></p>

7. In the Global Volume, add tonemapping, bloom and shadows midtone (use **Add Override**).

<p align="left"><img src="images/realight09.jpg" width = 50%></p>

8. Ambient Occlusion. The AO setting is slightly more difficult to set up than in previous versions of Unity, such as the one explained in the tutorial. You can either go to the **Assets > Settings > URP-HighFidelity-Renderer** or... 

<p align="left"><img src="images/realight10.jpg" width = 50%></p>

9. ... go to the **Project Settings > Graphics**. Double-click on **URP-HighFidelity** and you will get to the settings. Here you can find the **Depth and Opaque texture** which are useful with certain plugins such as water plugins.

<p align="left"><img src="images/realight11.jpg"></p>

<p align="left"><img src="images/realight12.jpg" width = 50%></p>

10. Double-click on the **URP-HighFidelity-Renderer** to access the renderer. At the bottom of the renderer, you will find the **Screen Space Ambient Occlusion (SSAO)** which replaces Ambient Occlusion (AO). Play with the radius and intensity. In the quality settings, keep the sample count low, and turn on the downsampling to keep a good frame rate. 

<p align="left"><img src="images/realight13.jpg" width = 50%></p>

11. Finally, and that's a nice trick from Sykoo, add a spotlight (Game Object > Light > Spotlight) to intensify the effect of the directional light and metallic objects. Turn off shadows and use the cull option to work on specific objects.  

<p align="left"><img src="images/realight14.jpg"/></p>
