# VRgarden tutorials: Terrain

There are many parameters to consider with terrains and best practice when you work with them in a VR project.

Here are a three important parameters to remember: heightmap resolution (resolution of the terrain), control texture resolution (texture painting detail) and base texture (far away terrain).

1. Heightmap resolution

Controls the resolution of the terrain shape itself (its hills, cliffs, depressions, etc.). The heightmap is a 2D grid of elevation values, each pixel represents a height sample.

	•	Higher resolution → more vertices → smoother, more detailed terrain geometry
	•	Lower resolution → blocky terrain, large steps between heights, lowres holes

Example: A heightmap resolution 513 means a grid of 513×513 height samples, the mesh produced will have 512×512 quads. 512 is not a great resolution but it is better for VR.

Affects: physical shape (mesh) of the terrain, holes resolution, performance

2. Control texture resolution (or splatmap resolution)

Controls how precisely you can paint textures onto the terrain. When you paint textures (grass texture here, mud texture there), those painted “maps” are encoded into control textures. Each pixel in the control texture says how different terrain layers blend.

	•	Higher resolution → sharper, more detailed painted areas
	•	Lower resolution → blurry blending, large fuzzy spots

Example: a control texture resolution 1024 means a 1024×1024 map for painting textures. Each pixel contains RGBA weights for 4 terrain layers (you can get more with tools like Microsplat).

Affects: Texture painting detail, sharpness of transitions between layers, size of brush strokes when painting

3. Base texture resolution (basemap resolution)

Controls the low-detail fallback texture Unity uses when the terrain is far away. At long distances, Unity replaces detailed splatmaps with a single baked “base map”, this is a simplified composite texture for performance.

	•	Higher resolution → sharper terrain at a distance
	•	Lower resolution → blurry terrain when far from the camera

Example: a base texture resolution 512 means a baked 512×512 texture per terrain tile used when camera is far away.

Affects: distant terrain appearance, rendering performance at far distance

## Unity Terrain Resolution Guide for VR

| Setting | Unity Default | Meaning|
| ------- | ------------- | -------|
|Heightmap Resolution | 513 | medium density|
|Control Texture Resolution (Splatmap) | 512 | medium-resolution texture painting|
|Base Texture Resolution | 1024 | sharp distant terrain|
|Detail Resolution | 1024 | grass/detail density|
|Detail Resolution Per Patch | 32 | detail pixels per patch|
| Alpha Map Resolution | 512 | same as control texture resolution|


