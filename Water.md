# VRgarden tutorials: Water Effects

There are many ways to create water in Unity. Is it a puddle, a small piece of water, a river, a lake or an ocean? It is recommended to use different software for different sizes of water. As an effect, it’s a particularly complicated one to render, and since VR is a very constrained technology, it can be tricky to make water work. One important setting to check is the Render Mode (Edit>Project Settings>XR Plugin Management). The Single Pass Instanced is recommended as it is the fastest but if you can’t see the water in your headset, try Multi Pass. Although it creates big files, consider Gaia Pro to create a complete environment with terrain and water. It works very well in VR and has underwater effects (see the Gaia Pro recipe).

## 1. River and Lake

A good and easy tool is R.A.M - River Auto Material 2023. Once you have imported the package, go to the **NatureManufacture Assets>River Auto Material>HD and URP Support Packs** folder and install the URP package to make it compatible.

<p align="left"><img src="images/water01.jpg"/></p>

1.1 You want to have a terrain before you get started. Once it’s done, go to **GameObject > 3D Object > Create a River Spline** (or a Lake Spline). In order to add points, use **CTRL + click on Left Button**. You can remove them using CTRL + SHIFT + click on Left Button and if you want to add a point in between, use **SHIFT + click on Left Button**. If you make a lake, just make sure that you close your circle.

<p align="left"><img src="images/water02.jpg"/></p>

1.2 The material will be pink at first but when you have finished shaping the river, you can add a water profile. Go to NatureManufacture Assets&gt;River Auto Material&gt;River Profiles and drag a profile to the Spline Profile in the Inspector. I used _R2_Profile_River_Mountain_.

<p align="left"><img src="images/water03.jpg"/></p>

1.3 You have many other options such as the River width (it can be changed for a specific part of the river in the Points Tab) or the UV (the resolution and the direction of the texture). An interesting option is the **Snap/Unsnap mesh to the terrain** so the river follows the shape of the terrain.

1.4 If you are using Microverse, install Genesis for MicroVerse. See this tutorial on [Genesis + RAM3](https://www.youtube.com/watch?v=INl6p1uANEY&themeRefresh=1).

<p align="left"><img src="images/water04.jpg"/></p>

## 2. Ocean

The best-looking water is <b>KWS Water System</b>, with which you can create underwater effects and create buildings underwater. Once installed, navigate to Game Object > Effect > Water. 

2.1 Setting up **KWS Water**. In order to get transparency on the Ocean, you should activate the **Depth Texture** and the **Opaque Texture** in the URP Renderer. Go to the Project Settings, choose Graphics and click on URP-HighFidelity. 

<p align="left"><img src="images/water05.jpg"/></p>
<p align="left"><img src="images/water06.jpg"/></p>

2.2 In order to create an underwater object, you need to consider the depth of your habitation. If it is too deep, there will be less light. Additionally, you must manually assign a shader to the surface materials that are inside: **KWS/WaterMask_Ignore**. If you create a window underwater, then you need to use the opposite shader called **KWS/WaterMask_DrawAlways**.

<p align="left"><img src="images/depth.jpg" width=50%></p>

2.3 Finally, KWS also works with Microverse, check the following tutorials:<br>
[KWS Integration](https://www.youtube.com/watch?v=yug1nQ66L6U)<br>
[KWS2 Integration](https://www.youtube.com/watch?v=r3gLyehoBVw)

## 3. Underwater Effect

If you are looking to create a simple underwater effect or add to the realism of your water, a simple caustic effect might just do the trick. The **Water Caustics Effect for URP v2** gives a variety of renderings and is compatible with URP.

<p align="left"><img src="images/water10.jpg" width=40%></p>

3.1 After installing the package, go to **GameObject > WaterCausticsModules > TexGen and Effect**.

<p align="left"><img src="images/water11.jpg"/></p>

3.2 The TexGenerator is the main element as it generates the caustics animated texture. You can change the scale in the transform, change the resolution, the waves / style.

<p align="left"><img src="images/water12.jpg"/></p>

## 4. Small piece of water

For a small piece of water, ***URP Water** is an easy-to-use water asset. First, you need to set the Depth Texture and the Opaque Texture as in the previous examples.

<p align="left"><img src="images/water13.jpg"/></p>

4.1 You need to create a material (+ sign, near the Assets) and choose URP Water > Standard in the list of shaders. Play with the options and look at the demo. In the mode, the flow is an interesting way to create movement in the water. The reflection can come from many places; use a reflection probe, as it is the easiest. The foam shows around the object that intersects with the water and the caustic is similar to the caustic effect seen earlier (only simpler).

## 5. Liquid Simulation (heavy)

If you want to create some liquid simulation, [Obi Fluid](https://assetstore.unity.com/packages/tools/physics/obi-fluid-63067) is an excellent tool, although it requires a significant amount of CPU power.

5.1 After installing the package, you will need to update the tool so it can work with URP. Open one of the scenes such as FluidViscosity. Open TestEnvironment in the hierarchy, move to the bottom, and change the material shader to lit.  

<p align="left"><img src="images/water14.jpg" width=80%></p>

5.2 Then go to the **Assets > Settings** and select URP-HighFidelity. Tick Depth Texture and Opaque Texture.

<p align="left"><img src="images/water15.jpg" width=80%></p>

5.3 Then click on the URP-HighFidelity-Renderer. At the bottom, click **Add Renderer Feature** then choose **Obi Fluid Renderer Feature**. Finally, in passes, click + then choose the type of transparency you prefer. Fluid Pass Transparent is a nice one. Press play and it should work!

<p align="left"><img src="images/water16.jpg" width=80%></p>

5.4 One more thing, in certain scenes, such as a FaucetAndBucket, some materials are still pink (see bucket, for example). To update default materials, you will need to go to Window>Rendering>Render Pipeline Converter. At the bottom, click Readonly Material Converter and Initialise and Convert.

<p align="left"><img src="images/water17.jpg" width=50%></p>

## 6. Liquid Simulation (light)

[Liquid Volume Pro 2](https://assetstore.unity.com/packages/vfx/shaders/liquid-volume-pro-2-129967) is an easy-to-use asset for creating liquids. It is similar to Liquid Volume but allows the use of multiple types of liquid at once, to create chemistry for example. The package contains multiple beakers and flasks as examples of ready-to-use containers. It's also easy to use programmatically to control the level of the liquid. Here is an example of code based on the scene with the CylinderFlask (all demo scenes are called Scene, unfortunately). Create an empty 3D object, insert the following code as a script and drag the flask into Liquid. Start the project and you should be able to change the level of the liquid interactively.

```
using UnityEngine;
using LiquidVolumeFX;

public class SliderController : MonoBehaviour
{
    public LiquidVolume liquid;
    private LiquidVolume lv;

    [Range(0f, 2f)]
    public float level = 0.5f;
    
    // Start is called before the first frame update
    void Start()
    {
        lv = liquid.GetComponent<LiquidVolume>();
    }

    // Update is called once per frame
    void Update()
    {
        level = Mathf.Clamp(level, 0f, 1f);
        lv.level = level;
    }
}
```

## 7. DIY Liquid 

You can create your own liquid if you prefer, using Unity Shader Graph. [Shader Graphs](https://www.youtube.com/watch?v=TbZYoSu1w8Y) are powerful ways to create textures and effects in Unity. The [liquid effect tutorial](https://www.youtube.com/watch?v=tI3USKIbnh0) is a complete tutorial on how to do that. The author also sells the result for $5. 

## 8. Add life to your water
You can add life to your water by adding fish, such as the 
[Fish School Bundle](https://assetstore.unity.com/packages/3d/characters/animals/fish/fish-school-bundle-31110)<be>
[Corals](https://assetstore.unity.com/packages/3d/vegetation/plants/corals-153595)<br>
[Lambis Shell](https://polyhaven.com/a/lambis_shell)**, Poly Haven. *Small Models › decor*
[Ocean Buoy](https://polyhaven.com/a/ocean_buoy) 
[Lateral Sea Marker](https://polyhaven.com/a/lateral_sea_marker)**, Poly Haven. Seen from below with their anchor chains. *Small Models › vehicles*
[Fishing boat – water vehicle](https://assetstore.unity.com/packages/slug/197154)

## More information
[RAM 3](https://www.youtube.com/watch?v=VI7CiHcemzU)<br>
[KWS Water System](https://www.youtube.com/watch?v=8_NSuJBELus)<br>
[Water Caustics Effect for URP v2](https://www.youtube.com/watch?v=0R-_6YSN31s)<br>
[Water Caustics Effect User Manual](https://hacoapp.com/asset/wce/v2/ManualPDF.pdf)<br>
[URP Water manual](https://yvgrafix.bitdocs.ai/share/d/NT0HV9q9FpgCZJZI)<br>
[Obi 7 User Manual](https://obi.virtualmethodstudio.com/manual/7.1/fluidrendering.html)<br>

