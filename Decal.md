# VRgarden tutorials: decal

1. Decals are materials that you use in play mode in order to make objects react interactively. For example, if you shoot at something, you can use a decal to simulate a bullet hole on a material. They require a few steps to set up and might slow down your rendering, so keep an eye on your FPS!</p>

2. Download and export a decal from Quixel Megascans, such as graffiti (no bigger than 2K).

<p align="left"><img src="images/decal01.jpg"/></p>

3. In the Assets, choose Settings and select URP-HighFidelity.

<p align="left"><img src="images/decal02.jpg"/></p>

4. In the inspector, click Add Renderer Feature and choose Decal.

<p align="left"><img src="images/decal03.jpg"/></p>

5. Find the Graffiti material and choose Decal (Shader Graphs).

<p align="left"><img src="images/decal04.jpg"/></p>

6. Move the albedo to Base Map and the Mask to Normal Map and click Fix Now. It’s also recommended to tick Enable GPU Instancing in the Advanced Options.

<p align="left"><img src="images/decal05.jpg"/></p>

7. In the GameObject menu, choose Rendering &gt; URP Decal Projector.

<p align="left"><img src="images/decal06.jpg"/></p>

8. Options. Place your Graffiti in the Material, then you have three options to adjust: the first is the projection (width, height and depth), the second is to crop the image and the third is to adjust the offset (so you can have all the decals in one image and select a specific one in this projector, for better rendering time).</p>

<p align="left"><img src="images/decal07.jpg"/></p>

9. Place the projector (the stamp-looking object) close to a 3D object, adjust the options if necessary and that’s it.

<p align="left"><img src="images/decal08.jpg"/></p>


