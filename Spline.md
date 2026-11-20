Splines tools make it easy to work with curves to create patterns or animations. This tutorial demonstrates how to use the Splines package to solve common spline use cases, animating a GameObject's position and rotation along a spline.</p>

1. Locate the spline tool in the scene's toolbar (top and bottom for options).

<p align="left"><img src="images/sspline04.jpg" width=50%></p>

2. Or go to GameObject > Spline > Draw Spline Tool... And start drawing, it's very similar to Adobe Illustrator.

<p align="left"><img src="images/sspline02.jpg" width=50%></p>

3. You can close the path such as the example below.

<p align="left"><img src="images/sspline03.jpg" width=50%></p>

4. Move the albedo to Base Map and the Mask to Normal Map and click Fix Now. It’s also recommended to enable the Advanced Options using the Enable GPU Instancing.

<p align="left"><img src="images/sspline05.jpg" width=50%></p>

5. To use the spline as an animation path, create a cube (for example) and attach a script called **Spline Animate**. Drag your spline from hierarchy to the spline container. 

<p align="left"><img src="images/sspline06.jpg" width=50%></p>

6. You can also use spline as an instantation (a blueprint that you duplicate), I have imported a plank and attached a script called **Spline Instantiate**. Drag the plank (Wooden Slab) the the item to instantiate decide how it aligns and how many instantiations (500 here). Once you have finished, you can bake so you select them individually. In the items to instantate, you can add more than one element and decide for a repartition (10%-90% or 50%-50% for example. 

<p align="left"><img src="images/sspline07.jpg" width=50%></p>
<p align="left"><img src="images/sspline08.jpg" width=50%></p>

For more information, watch the excellent tutorial on Spline by the Unity team. 
<br>[Spline Package Tutorial](https://www.youtube.com/watch?v=IJbH5OZa_is)

Also, install the package [Spline Tools for Unity Splines](https://assetstore.unity.com/packages/tools/utilities/spline-tools-for-unity-splines-371434) which provides more options.

Other Splines packages:
<br>[Dreamteck Splines](https://assetstore.unity.com/packages/tools/utilities/dreamteck-splines-61926) | [User Manual](https://dreamteck-splines.netlify.app/#/)
<br>[Spline Architect](https://assetstore.unity.com/packages/package/324111)
<br>[Spline Mesher Pro](https://assetstore.unity.com/packages/package/338468)