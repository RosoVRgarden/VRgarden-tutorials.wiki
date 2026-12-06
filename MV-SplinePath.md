Spline Path

Spline Path gives you the ability to create paths that affect the height or texturing of the terrain, and can clear trees and details from their path. 

To create a path, create a new spline using the Spline Tool (scene toolbar) and create a path. The process is similar to the work in Adobe Illustrator. In other words, a spline is just a [bezier curve](https://en.wikipedia.org/wiki/Bézier_curve). It uses Unity’s Spline system, which also has features for placing objects along splines and generating meshes, if you want to learn more about those. 

Add SplinePath as a script component to the spline, and make sure the game objects are under the MicroVerse game object.
 
You can have the spline modify the heightmap or splat map (a texture that allows you to select textures), and control the area around the spline (width) and falloff (smoothness) of the effect. The texturing area lets you choose a layer to paint where the spline is with its own width/smoothness setting, and an embankment texture for the sides of the trail. You can also apply noise to the texturing to create a more broken look to the trail. 

You can also specify width/smoothness for clearing trees and details from the path. 

<p align="left"><img src="images/spline.jpg" width=50%></p>

Source: Microverse Documentation


