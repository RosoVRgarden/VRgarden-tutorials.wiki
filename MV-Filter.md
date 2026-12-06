## Understanding Noise

<p align="left"><img src="images/noise.jpg"></p>

Noise options appear in many places in MicroVerse. You can select the type of noise: Simple, FBM, Worley, Worm, WormFBM or Texture. Next to the noise type is a “P” (preview) button, which shows you what the noise looks like on the terrain.

The inline preview in the editor shows a sample of the noise, with blue for values below 0 and red for values above 1. You can use the slider below the preview to adjust the range of the visualisation, so that you can see the range of the values.

Noise can be in World or Stamp space. In World space, the noise is based on the world position; in Stamp space, it is based on the position of the stamp. In other words, when you move a stamp in World space, it moves through a consistent noise pattern across the terrain, whereas in Stamp space, the noise moves and rotates with the stamp.

You can use Frequency to change the size of the noise pattern, Amplitude to control the contrast, Offset to reposition the noise, and Balance to shift the centre point of the noise towards white or black. Note that a negative amplitude inverts the noise, and that noise values can go above 1 or below 0. In Texture mode, you can supply your own texture and also set its rotation, scale and offset.

## Using Filters

<p align="left"><img src="images/noise2.jpg"></p>

Filters are a great way to place content based on the height, slope, angle, curvature or flow of the terrain. As with noise, a preview button shows the effect of each filter. When the type is set to Simple, each filter has range and smoothing parameters. For instance, in the example above, the texture appears at full opacity from 30 to 60 metres above 0, and fades in and out over 20 metres on either side. This means that the texture does not appear at 10 metres, is fully visible by 30 metres, begins to fade out at 60 metres, and is completely gone at 80 metres.

In most cases, Simple filters are enough and very easy to work with. Alternatively, you can set Filter Type to Curve, which lets you describe the filter with an animation curve. This allows much more complex filters, but they can be harder to understand.

In Curve mode, clicking on the curve opens Unity’s curve editor, where you can edit it. All curves are in 0–1 space, so for a height filter, the Y axis represents the weight of the texture and the X axis represents the terrain height (also 0–1). If your terrain is 600 metres high, the curve in this example ramps the texture weight from 0 to 1 over the first 150 metres, stays at full value until 450 metres, and then ramps back down to 0.

<p align="left"><img src="images/noise3.jpg"></p>

Slope filtering lets you apply textures based on the steepness of the terrain, while angle filtering is based on the direction it faces. Curvature filtering is based on whether the terrain is concave or convex. Curvature values range from 0 to 1, with the lower half (0–0.5) representing concave areas and the upper half (0.5–1) representing convex areas. Flow filtering simulates water running across the surface and identifies where sediment would be deposited.

<p align="left"><img src="images/noise4.jpg"></p>

Height filtering · Slope filtering · Angle filtering · Curvature filtering (heavy convexity)

<p align="left"><img src="images/noise5.jpg"></p>

This example was created entirely with the flow filter. Low values place the rock (where little water flows), and high values place the sand (where a lot of water flows).

<p align="left"><img src="images/noise6.jpg"></p>

Finally, each filter also has its own noise option, which modifies the filter’s input.

## Genesis Pro

[Genesis Pro for MicroVerse](https://www.youtube.com/watch?v=Ts0wYdK97qM&t=238s) makes these tasks a lot easier. After installing the package, go to window > Genesis Pro > Quick Launch. It offers many options, but three are particularly useful as they come with many presets. The Stamp Creator, for example, helps you dragging in a couple of textures that you can mix depending on the slope and curvature of the terrain. Open the Asset Gallery, search for Terrain Layers and drag a couple of textures in the Texture tab of the Stamp Creator (use shift to add more than one). Then use the Filter preset to change the relation between the textures. Gentle Slope will add a slope to the currently selected texture (such as sand) or strong hollow to make bigger dents in the sand. Watch the tutorial.   

Source: Microverse Documentation<br>
[MicroVerse's Falloff, Noise, and Filters systems](https://www.youtube.com/watch?v=J1a2JIKKhqI)