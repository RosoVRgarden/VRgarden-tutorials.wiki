# VRgarden tutorials: Emissive Lighting (Monkey project)

1. Create a new project using the <b>3D URP template</b>.<span class="Apple-converted-space"> </span></p>

2. Import Monkey.blend + Room.blend, check that the Generate Lightmap UV is on when you import the monkey and assemble them in the following way;</p>

<p align="left"><img src="images/monkey01.jpg"/></p>

3. This scene is completely indoor so you can remove **Directional Light** and in the lighting tab (Window>Rendering>Lighting), also remove the Skybox Material and the Sun Source (if any). In the Environmental Lighting, change Ambient Color to black. When there is no more light in the scene, you can turn ON **the scene lighting** (light bulb in the scene window, next to 2D).

<p align="left"><img src="images/monkey02.jpg"/></p>

4. Create a **plane**(scale 0.2) and place it on the right wall behind the monkey.</p>

5. Create a <b>Material</b> (assets&gt;create&gt;material) that you call Orange. Turn on the Emission and change the colour to Orange.

<p align="left"><img src="images/monkey03.jpg"/></p>

6. In order to re-enable the light, select the **static** option (Contribute GI) on all the layers and generate lighting (since it’s a small scene, you can toggle the Auto Generate option).<br>

<p align="left"><img src="images/monkey04.jpg"/></p>
<p align="left"><img src="images/monkey05.jpg"/></p>

7.Create another **plane** (scale 0.2) and place it on the left wall behind the monkey, then create another **Material** (assets>create>material) that you call Blue. Turn on the Emission and choose a colour close to Blue.

8. Play with in the <b>Lighting Settings</b>.
- Increase the Lightmap size to 512<br>
- Remove the compression <br>
- Increase the padding (12) and the resolution (100) if you have any bleeding

9. Add some **Ambient Occlusion** (shadow between two areas
- Max distance 0.7
- Indirect Contribution 0.1

10. Finally, add a **Global Volume** (GameObject>Volume>Global Volume).
Click New, then Add Override, and choose Bloom.

<p align="left"><img src="images/monkey07.jpg"/></p>

This tutorial is based on [Brackeys tutorial on lighting](https://www.youtube.com/watch?v=VnG2gOKV9dw)

