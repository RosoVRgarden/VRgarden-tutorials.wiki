# VRgarden tutorials: Terrain Advanced

There are many parameters to consider with terrains and best practices when you work with them in a VR project. You will find those parameters in the Terrain Settings.

<p align="left"><img src="images/teradv01.jpg" width=50%></p>



## The mesh resolution

The first settings relate to the mesh resolution: width, length and height of the terrain but also the **detail resolution per patch** and the **detail resolution**.

<p align="left"><img src="images/teradv02.jpg" width=50%></p>

In terrains, Unity does not render every pixel individually. Instead, it groups detail pixels into patches, each drawn as one batch.

Detail Resolution Per Patch controls the size of each patch. It can be 16, 32 (PC VR) or 64 (VR); 16, for example, means 16×16 detail pixels. Bigger patches = fewer patches = fewer draw calls = better performance but also less precise culling (Unity may draw grass for a big patch even if only a small corner is visible).

The Detail Resolution determines how dense the grass/detail map is. The terrain stores all grass and small detail objects (not trees) in a 2D texture called the detail map, and this map defines where grass appears. A Detail Resolution of 512 means the terrain has a 512×512 detail map.

***How do the two work together?**

If terrain detail resolution = 512 and detail per patch = 32: 
- 512 ÷ 32 = 16 patches across the terrain
- 16 × 16 = 256 total patches

Increase the resolution but keep patches small → more patches → many draw calls.
Decrease the resolution and increase patch size → very few patches → higher performance, worse quality.

## The texture resolutions

Here are the main parameters: heightmap resolution (resolution of the terrain), control texture resolution (texture painting detail) and base texture (far away terrain).

<p align="left"><img src="images/teradv03.jpg" width=50%></p>

### Heightmap resolution

Controls the resolution of the terrain shape itself (its hills, cliffs, depressions, etc.). The heightmap is a 2D grid of elevation values; each pixel represents a height sample.

	Higher res. → more vertices → smoother, more detailed terrain geometry
	Lower res. → blocky terrain, large steps between heights, lowres holes

Example: A heightmap resolution 513 means a grid of 513×513 height samples (or 512×512 quads). 512 is not a great resolution but it is better for VR.

Affects: physical shape (mesh) of the terrain, holes resolution, performance

<p align="left"><img src="images/teradv04.jpg" width=50%></p>

_Figure. From left to right: Heightmap resolution of 513, 1025, 2049 (2^X + 1)_ 

### Control texture resolution (or splatmap resolution)

Controls how precisely you can paint textures onto the terrain. When you paint textures (grass texture here, mud texture there), those painted “maps” are encoded into control textures. Each pixel in the control texture says how different terrain layers blend.

	•	Higher res. → sharper, more detailed painted areas
	•	Lower res. → blurry blending, large fuzzy spots

Example: a control texture resolution 1024 means a 1024×1024 map for painting textures. Each pixel contains RGBA weights for 4 terrain layers (you can get more with tools like Microsplat).

Affects: Texture painting detail, sharpness of transitions between layers, size of brush strokes when painting

### Base texture resolution (basemap resolution)

Controls the low-detail fallback texture Unity uses when the terrain is far away. At long distances, Unity replaces detailed splatmaps with a single baked “base map”; this is a simplified composite texture for performance.

	•	Higher res. → sharper terrain at a distance
	•	Lower res. → blurry terrain when far from the camera

Example: a base texture resolution 512 means a baked 512×512 texture per terrain tile used when the camera is far away.

Affects: distant terrain appearance, rendering performance at far distance

## Unity Terrain Resolution Guide for VR

| Setting | Unity | Note|
| ------- | ------------- | -------|
|**The mesh resolution**|||
|Detail Resolution Per Patch| 32 | patch is 32×32 detail pixels|
|Detail Resolution|512|512×512 detail map|
|**The texture resolutions**|||
|Heightmap Resolution | 513 | medium density|
|Control Texture Resolution (Splatmap) | 512 | medium-resolution texture painting|
|Base Texture Resolution | 1024 | sharp distant terrain|
|Detail Resolution | 1024 | grass/detail density|
|Detail Resolution Per Patch | 32 | detail pixels per patch|
| Alpha Map Resolution | 512 | same as control texture resolution|


