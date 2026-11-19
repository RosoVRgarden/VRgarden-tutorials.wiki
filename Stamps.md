# Microverse Stamps

Stamp is the core concept of Microverse. It can affect a specific area or everywhere. It can be procedural (calculation, such as a filter) or contextual (relation, such as occlusion).
- A stamp might represent placing a mountain, putting textures on slopes, spawning trees, or preventing trees from spawning in an area. 
- Stamps can be filtered by the results of stamps before them. For instance, a texturing stamp can filter based on the height, slope, angle, curvature, or flow of the height stamps computed before it.
- Stamps are applied in output order (heights> texturing> trees> details), and then by their order in the hierarchy

## Tree Stamp

Tree stamps place vegetation across the terrain. You can add vegetation prefabs directly to the tree stamp, and they are added automatically to the terrains that use it. A single tree stamp can hold several vegetation prefabs. Think of each tree stamp as one "system", with variations within it.

<p align="left"><img src="images/tree.jpg" width=50%></p>

## Details Stamp

The details stamp is for Unity's detail system. It is designed for things that can freely overlap and still look fine, such as grasses and flowers.

It does not "place grass" the way the tree system places trees. Instead, the Unity detail system stores a texture for each detail stamp, sized according to the terrain's detail resolution. For example, if your terrain is 1024 meters wide and its detail resolution is 1024, each pixel covers 1 meter of terrain.

<p align="left"><img src="images/detail.jpg" width=50%></p>

## Occlusion Stamp

The occlusion stamp prevents things from appearing in a given area. It writes into the occlusion mask and blocks later stamps from adding their effect to that area.

<p align="left"><img src="images/occlusion.jpg" width=50%></p>

## Clear Stamp

The clear stamp removes the data of earlier stamps. Where the occlusion stamp blocks later stamps, the clear stamp clears what earlier stamps have added.

> The clear stamp only works with trees and details.

<p align="left"><img src="images/clear.jpg" width=50%></p>

## Hole Stamp

The hole stamp creates holes in the terrain. Use the falloff system and the stamp's placement to set where the hole appears.

## Height Area Effect Stamp

The height area effect stamp lets you "post-process" height data. Its effects apply to any height stamp below it in the hierarchy. It works like other stamps, with falloff controls, but applies its effect to the existing data under it.

Available effects:

| Effect | What it does |
|---|---|
| **Terrace** | Creates a stair-step effect on the terrain. |
| **Beach** | Pulls the heights closer to the stamp's world position. This is very useful for beaches, which usually slope gently around the shoreline because of water erosion and sand deposits. |
| **Remap Curve** | Remaps all heights in the area using a curve you provide. |
| **Noise** | Applies noise to the heights in the area, combined using a blending mode. |

## Mesh Stamp

The mesh stamp uses a game object in your scene to shape the terrain:

- **Add mode:** the terrain is pulled up to match the top of the mesh.
- **Subtract mode:** the terrain is pushed down to match the bottom of the mesh.

Blur and offset settings let you smooth the result. This is very useful for blending the terrain into objects, for example raising the terrain to meet rocks or carving out space for an object.

<p align="left"><img src="images/mesh.jpg" width=50%></p>

## Copy/Paste Stamp

The copy/paste stamp lets you customize an area with Unity's paint tools, or copy an area you like. It is an extremely powerful way to use the traditional terrain tools non-destructively.

## Ambient Area

If you have the **MicroVerse - Ambiance** module installed, you can place areas of ambient sound effects and music. Use the same kind of falloff to limit them to specific areas of the world.

source: [Microverse Documentation](https://docs.google.com/document/d/1R4Ru7GKdVLLNVmfVwcX7RPRPrvkN0l36LNqm9LIMtno/edit?tab=t.0)

Source: Microverse Documentation