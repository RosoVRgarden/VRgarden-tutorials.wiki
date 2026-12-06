# VRgarden: working with a scene

This page recommends a series of tools that you will want to use to facilitate work when you working on your scene such as navigation, to help you navigate in your project or in the scene itself, prefab management to help you transfer and organise your prefabs and pivot settings to help you fix the pivot (or anchor) of your project.

## Navigation

SceneNav and QuickNav are two essential tools that will set then you navigate between folders (QuickNav) or places in your scene (SceneMark) in Unity.

SceneMark
<p align="left"><img src="images/scenmark.jpg" width=50%></p>

QuickNav
<p align="left"><img src="images/quicknav.jpg" width=50%></p>

## Asset Management

**Unity Asset Library**: Currently in an experimental phase (so it may crash or have other issues), the Asset Library is one of the most promising and easy-to-use tools available at the moment. You can search for an asset across all of your purchased assets, preview it and place it in your scene. To do this, click the **Settings button** on the right, select **My Assets** and choose the **Realistic style**. Install it through the package manager, by entering the following in the name field: **com.unity.asset-library**. More details about the [installation](https://docs.unity.com/en-us/asset-store/asset-library/plugin-introduction).

<p align="left"><img src="images/assetlibrary.jpg"></p>

**Prefab World Builder** is a good tool for collecting prefabs (objects) in one scene then place them in another scene. Once installed, you can find it in the **Tool menu**, under Plugin Master. You only need the prop placement toolbar so remove all the others. it has many options such as creating shapes, using gravity or simply pin the object (the most useful one). It will place these object in its own hierarchy (in Prefab World Builder > Palette > Pin, for example) so make sure to open it the first time you pin objects. Also Open the Palette tab and place it next to the hierarchy to collect objects in Archviz for example. 

<p align="left"><img src="images/prefab.jpg" width=50%></p>

When you work with assets from Archviz, this is particularly easy as you pick up prefabs that you will need in the scene then go back in your scene to decide where to put them. 

<p align="left"><img src="images/prefab1.jpg" width=50%></p>

If you have a prefab (blue), it's the easiest as you simply drag the prefab to palette. With meshes, materials and sounds, it's slightly more complicated. You need to select the GameObject in the Scene and look at its components in the Inspector. Click on the Mesh inside a MeshFilter or the Material inside a MeshRenderer. You can copy the mesh to the palette but not the material so once you have placed (pinned) the object, you will need to select the mesh again and the material should be visible in the project. Drag the material in the inspector. 

<p align="left"><img src="images/prefab6.jpg" width=50%></p>

At the end of your building session, I recommend deleting the Prefab World Builder from your project as it takes a big part of your scene screen.

<p align="left"><img src="images/prefab3.jpg"></p>

## Asset placement

YAPP works specifically with the placement of assets. It allows you to organise a space that requires a certain level of randomness (a pile of rubbish, for example, see [tutorial](https://www.youtube.com/watch?v=zcMkZx0v8eg)). To use YAPP, select it from the GameObject menu.

<p align="left"><img src="images/prefab4.jpg" width=50%></p>

Create a **container** by clicking new. In Unity, a container is a data reference that holds data rather than objects. Then you can drop some prefabs from your assets then use the brush / spline to organise those objects in an interesting way. If you are building an hydroponic farm, for example, it will help you organise the plants vertically or horizontally. 

<p align="left"><img src="images/prefab5.jpg" width=50%></p>

[Grabbit 2](https://www.youtube.com/watch?v=kFyTxSJU9nE&t=35s) is another similar tool that relies more on physics for more realistic effects, here is a comparison between the two. Here is a [quick start](https://jungleteam.org/docs/grabbit/quickstart/).

| Feature | YAPP (Yet Another Prefab Painter) | Grabbit 2 |
|---|---|---|
| **Core Workflow** | Brush & Spline Painting for rapid mass instantiation | Physics Transform Manipulation for realistic prop placement |
| **Best Use Case** | Forests, grass, rock clusters, fences, and terrain detailing | Interior clutter, stacked crates, debris piles, and shelf dressing |
| **Physics Simulation** | Basic physics drop and anti-gravity brush tools | Live edit-mode physics loop with collision and gravity |
| **Collider Requirements** | Relies on existing scene colliders or terrain surfaces | Generates temporary or baked convex colliders on the fly |

## Pivot Settings

Pivots (or anchors) are one of the most annoying things in Unity. This tool will allow you to change the pivot temporarily or definitively. Once installed, press the 'u' button to call power pivot. Then use the 'v' button to snap to one of the vertices or vertex. To modify a pivot permanently you will have to select the Cursor tab (first one) and then choose the Change Pivot Mode. Once you have placed the pivot at the right place, you can then click Save. The mesh will be changed to a new mesh ending with pp (power pivot). You can always revert back if necessary. 

<p align="left"><img src="images/pivot.jpg" width=50%></p>

Alternatively, you can either change the [[pivot]] manually or by exporting your object in Rhino by centering it on [0,0,0] which is the easiest.

## Prefab World Filter Tutorials

[Brush Settings](https://youtu.be/PHrlTcsWLmw)<br>
[Multi-brush Settings](https://youtu.be/EZPA_trqCJ8)<br>
[Common Paint Tool Settings](https://youtu.be/bwJhR2Pkaog)<br>
[Basic Palette Features](https://youtu.be/_3Hat-knL8U)<br>
[Pin Tool](https://youtu.be/8l8n4KbuT98)<br>
[Brush Tool](https://youtu.be/lss7K562iSM)<br>

Advanced Tools:<br>
[Advanced Palette Features](https://youtu.be/2OqcYYxsP-0)<br>
[Terrain Flattening](https://youtu.be/BbjQsBBOQ2s)<br>
[Line Tool](https://youtu.be/2iN4eoq0nEM)<br>
[Persistent Line Data](https://youtu.be/_PW5Rke5Di0)<br>
[Selection Tool](https://youtu.be/ypmiijBAgr0)<br>
[Ground with strong angles](https://youtu.be/V3OtOM2WvmM)



