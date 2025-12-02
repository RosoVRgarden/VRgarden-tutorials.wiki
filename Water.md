# VRgarden tutorials: Water Effects

There are many ways to create water in Unity. Is it a puddle, a small piece of water, a river, a lake or an ocean? It is recommended to use different pieces of softwares for different sizes of water. As an effect, it’s a particularly complicated one to render and since VR is a very constrained technology, it’s can be tricky to make water work. One important setting to check is the Render Mode (Edit>Project Settings>XR Plugin Management). The Single Pass Instanced is recommended as it is the fastest but if you can’t see the water in your headset, try Multi pass. Although it creates big files, consider Gaia Pro to create a complete environment with terrain and water. It works very well in VR and has underwater effects (see the Gaia Pro recipe).

## 1. River and Lake

A good and easy tool is R.A.M - River Auto Material 2023. Once you have imported the package, go to the **NatureManufacture Assets>River Auto Material>HD and URP Support Packs** folder and install the URP package to make it compatible.

<p align="left"><img src="images/water01.jpg"/></p>

1.1 You want to have a terrain before you get started. Once it’s done, go to **GameObject > 3D Object > Create a River Spline** (or a Lake Spline). In order to add points, use **CTRL + click on Left Button**. You can remove them using CTRL + SHIFT + click on Left Button and if you want to add a point in between, use **SHIFT + click on Left Button**. If you make lake, just make sure that you close your circle.

<p align="left"><img src="images/water02.jpg"/></p>

1.2 The material will be pink at first but when you have finished shaping the river, you can add a water profile. Go to NatureManufacture Assets&gt;River Auto Material&gt;River Profiles and drag a profile to the Spline Profile in the Inspector. I used _R2_Profile_River_Mountain_.

<p align="left"><img src="images/water03.jpg"/></p>

1.3 You have many other options such as the the River width (it can be changed for a specific part of the river in the Points Tab) or the UV (the resolution and the direction of the texture). An interesting option is the **Snap/Unsnap mesh to the terrain** so the river follows the shape of the terrain.

1.4 If you are using Microverse, install Genesis for MicroVerse. See this tutorial on [Genesis + RAM3](https://www.youtube.com/watch?v=INl6p1uANEY&themeRefresh=1).

<p align="left"><img src="images/water04.jpg"/></p>

## 2. Ocean

The best looking water is <b>KWS Water System</b> where you can create underwater effect and create buildings underwater.

2.1 Setting up **KWS Water**. In order to get transparency on the Ocean, you should activate the **Depth Texture** and the **Opaque Texture** in the URP Renderer. Go to the Project Settings, choose Graphics and click on URP-HighFidelity. 

<p align="left"><img src="images/water05.jpg"/></p>
<p align="left"><img src="images/water06.jpg"/></p>

2.2 In order to make underwater object, you need to manually add a shader to the surfaces that are inside: **KWS>WaterMask_Ignore**. If you do a window underwater, then you need to use the opposite shader called **KWS>WaterMask_DrawAlways**

2.3 Finally KWS also works with Microverse, check these tutorials. 
[KWS Integration](https://www.youtube.com/watch?v=yug1nQ66L6U)
[KWS2 Integration](https://www.youtube.com/watch?v=QqtzCWUgEW4)

## 3. Underwater Effect

As discussed earlier, KWS or Gaia Pro have good underwater capabilities. If you are looking to create a simple underwater effect or add to the realism of your water, a simple caustic effect might just do the trick. The **Water Caustics Effect for URP v2** gives a variety of renderings and is compatible with URP.

<p align="left"><img src="images/water10.jpg"/></p>

3.1 After installing the package, go to GameObject>WaterCausticsModules>TexGen and Effect.

<p align="left"><img src="images/water11.jpg"/></p>

3.2 The TexGenerator is the main element as it generates the caustics animated texture. You can change the scale in the transform, change the resolution, the waves / style.

<p align="left"><img src="images/water12.jpg"/></p>

## 4. Small piece of water

For a small piece of water, **URP Water** is an easy to use water. First you need to set the Depth Texture and the Opaque Texture as in the previous examples.

<p align="left"><img src="images/water13.jpg"/></p>

4.1 You need to create a material (+ sign, near the Assets) and choose URP Water > Standard in the list of shaders. Play with the options and look at the demo. In the mode, the flow is an interesting way to create movement in the water. The reflexion can come from many places, use a reflexion probe as it is the easiest. The foam shows around the object that intersects with the water and the caustic is similar to the caustic effect seen earlier (only simpler).

## 5. Add life to your water
You can add life to your water by adding fish, such as the [Fish School Bundle](https://assetstore.unity.com/account/assets) or [corals](https://assetstore.unity.com/packages/3d/vegetation/plants/corals-153595)

## More information
<p class="p4"><span class="s2">RAM 3 - <a href="https://www.youtube.com/watch?v=VI7CiHcemzU"><span class="s3">https://www.youtube.com/watch?v=VI7CiHcemzU</span></a></span></p>
<p class="p4"><span class="s2">KWS Water System: <a href="https://www.youtube.com/watch?v=8_NSuJBELus"><span class="s3">https://www.youtube.com/watch?v=8_NSuJBELus</span></a></span></p>
<p class="p4"><span class="s2">Water Caustics Effect for URP v2: <a href="https://www.youtube.com/watch?v=0R-_6YSN31s"><span class="s3">https://www.youtube.com/watch?v=0R-_6YSN31s</span></a></span></p>
<p class="p4"><span class="s2">Water Caustics Effect Manual: <a href="https://hacoapp.com/asset/wce/v2/ManualPDF.pdf"><span class="s3">https://hacoapp.com/asset/wce/v2/ManualPDF.pdf</span></a></span></p>
<p class="p4"><span class="s2">URP Water manual: <a href="https://yvgrafix.bitdocs.ai/share/d/NT0HV9q9FpgCZJZI"><span class="s3">https://yvgrafix.bitdocs.ai/share/d/NT0HV9q9FpgCZJZI</span></a></span></p>

