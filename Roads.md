# VRgarden Roads

Roads can add an extra layer of realism when you create your site. There are two main solutions using the tools available in the VRgarden. The first is [EasyRoad 3D](https://www.easyroads3d.com). It is very complete, easy at first but can be rather complex when you consider all the options available. I will present the first steps to get you going. The second one is part of Microverse, an extra package that you can download in order to create [Roads](https://assetstore.unity.com/packages/tools/terrain/microverse-roads-208590) in Microverse.

<p align="left"><img src="images/easyroad0.jpg" width=100%></p>

## EasyRoads 3D

1. EasyRoads 3D is not a single package but a set of three. I recommend installing the main package and the demo, as it gives you access to a wider choice of road types. The HD Roads will also give you higher quality roads if that is necessary for your project. As a package, it offers many advantages, such as dynamic crossings with customisable options including X and T junctions as well as roundabouts. It also supports side objects, allowing you to generate guard rails, fences, walls, lamp posts, tree lines and power lines.

<p align="left"><img src="images/easyroad1.jpg" width=100%></p>

You can also create bridges, and the system works particularly well with the Unity Terrain tool if you want to design roads in mountainous environments (see the demo). Another useful feature is the ability to import road data from [OpenStreetMap](https://www.openstreetmap.org/#map=18/24.171045/120.636969). It also works with RealWorld Terrain, although using it on very large terrains with many roads is not recommended.

2. After importing the main package and the demo, you will need to update the URP shader to the current version. They are in the SRP Support Packages (URP 14.0.x for Unity 2022.2; URP 17.2.x for Unity 6.2, etc.). Update the main package and the demo. Also check the demo to see the possibilities. 

<p align="left"><img src="images/easyroad2.jpg" width=50%></p>

3. Once you are ready, open your scene and install EasyRoads into your project. The software will want to update your scene with all the new roads and sides available from the demo; say yes to both. 

<p align="left"><img src="images/easyroad3.jpg" width=40%><img src="images/easyroad4.jpg" width=40%></p>

4. It's advisable to create a terrain before starting. 

5. Click on the Road Network in the hierarchy, choose one type of road and shift-click in the scene to create a spline. You will need two points to see a road. 

<p align="left"><img src="images/easyroad5.jpg" width=50%></p>

Here are some of the roads available in your project:

<p align="left"><img src="images/easyroad6.jpg" width=40%></p>

6. Another option is to create a crossing.

<p align="left"><img src="images/easyroad7.jpg" width=50%></p>

7. To rebuild the terrain when the road doesn't follow the terrain properly: click Build Terrain(s). 

<p align="left"><img src="images/easyroad8.jpg" width=50%></p>

8. To add side objects, you can select them here.

<p align="left"><img src="images/easyroad9.jpg" width=50%></p>

[EasyRoad Shortcuts](https://www.easyroads3d.com/v3/html/shortcuts.html)
[EasyRoad Manual](https://www.easyroads3d.com/v3/manualv3.html)

## Microverse Roads

In order to use roads in [[Microverse]], you need to install the Microverse-core and Microverse Roads packages. The road will only work on a terrain that has Microverse installed. Additionally, for more choices in textures, you should install Road Textures for Microverse Roads.

1. In the Microverse browser, choose the **Roads tab**, then pick an intersection.

<p align="left"><img src="images/mv01.jpg" width=50%></p>

2. On the intersection, double-click on one of the directions to create a road connecting to the intersection.

<p align="left"><img src="images/mv02.jpg" width=50%></p>

3. It creates an automatic spline that you can move around to extend the road.

<p align="left"><img src="images/mv03.jpg" width=50%></p>

4. You can also extend the road by adding (click +) some splines in the road. 

<p align="left"><img src="images/mv04.jpg" width=100%></p>

5. In the road script, you can correct some issues with the road using options such as Modifies Terrain and Allow Roll. You can also choose some options particular to this road.

<p align="left"><img src="images/mv05.jpg" width=50%></p>

6. Check Microverse tutorials for more information: [Demo](https://www.youtube.com/watch?v=PI0HSqP78EY&t=568s), [Intersections](https://www.youtube.com/watch?v=YGa3-yb3WlU), [Road Textures](https://www.youtube.com/watch?time_continue=113&v=WGPTNAFOjAY&embeds_referring_euri=https%3A%2F%2Fassetstore.unity.com%2F&embeds_referring_origin=https%3A%2F%2Fassetstore.unity.com&source_ve_path=Mjg2NjY), [Cave](https://www.youtube.com/watch?v=t1JJGItdVsQ)