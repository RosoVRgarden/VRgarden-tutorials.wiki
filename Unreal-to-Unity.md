# Exporting an Unreal level to Unity with UnrealToUnity

UnrealToUnity is a paid Unreal plugin by Ciprian Stanciu. It exports a whole Unreal level as a ready-made Unity project, including meshes with LODs, collision, materials, textures, lights, decals, skinned meshes, animations and object placement.

This tutorial follows the developer's video, [Unreal to Unity Exporter Tutorial](https://www.youtube.com/watch?v=thGvNU1WH58) (January 2021, recorded with UE 4.26). The steps have been updated for UE 5.x and the plugin's current version. The menu names come from the plugin's documentation, not from the video's narration, so check them against the video while you work.

## Before you start

| You need | Version |
| --- | --- |
| Unreal Engine | 4.27 or 5.0–5.8, on Windows or macOS |
| Unity, URP or HDRP | 2021.2.7 or newer (URP/HDRP 11.0 or newer) |
| The plugin | [Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/exporter-for-unreal-to-unity-2025-295368) |

Decide on your Unity render pipeline (Built-in, URP or HDRP) before you export, because the export options depend on it. Large levels need a lot of GPU memory: the developer warns that GPUs with about 8 GB can crash.

## Step 1: Create or open the Unreal project

1. Open a new Unreal project, using blank and C++.
2. Import the level you want to export to Unity.
3. Note whether the level has a landscape or foliage; these need extra preparation (see Steps 4 and 5). If it has a landscape, you'll later run the plugin's **ConvertLandscapesToStaticMeshes** option, which keeps the terrain's materials and textures. If it has foliage, either convert the instances to static mesh actors or keep them as instances.

## Step 2: Install the plugin (video 2:25)

Install the plugin through the Package Manager in Unity. Go to the Project tab, find the Assets folder and the UnrealToUnity folder. Right-click on **UnrealToUnity_With_Binaries** and choose Reveal in Finder. Unzip and use the plugin build that matches your exact engine version. The 5.8.1 version of the plugin works in Unreal 5.8.4. 

<p align="left"><img src="images/unityplugin.jpg" width=50%></p>

Copy the plugin into the Unreal project; the project is in **/User/Documents/Unreal Projects/**

<p align="left"><img src="images/ueplugin.jpg" width=50%></p>

Note: The Mac folder in the Binaries and Intermediate will be created in Step 3. 

## Step 3: Open the project with the plugin enabled (video 3:30)

1. Open the project. If you installed it into the project's `Plugins` folder, the editor will ask to rebuild modules: Missing Towards Unity Modules. Click **Yes**. On a Mac, this needs a working Xcode (see [[Installing Unreal Engine on a Mac]]) or it will fail. 

<p align="left"><img src="images/compilation.jpg" width=50%></p>

2. Find the plugin's controls in the level editor. In the video they're on the toolbar, but their location varies between versions.

<p align="left"><img src="images/unreal.jpg" width=1000%></p>

## Step 4: Export the level (video 5:35)

1. Prepare the level. If it has a landscape, run **ConvertLandscapesToStaticMeshes**. For foliage, convert the instances to static mesh actors, or keep them as instances and use the terrain workflow in Step 5.
2. Start the export from the plugin's controls and choose an output folder for the Unity project.
3. **Set the export options:**
   - Render pipeline: Built-in, URP or HDRP, to match your Unity project.
   - Materials: the default custom shaders come closest to the Unreal look. Use **BakeTextures** if you'd rather have Unity's standard shaders, at the cost of more textures and GPU memory.
   - Nanite meshes: export the full-detail mesh, not the coarse (simplified) one, unless you need a lighter scene.
   - Skinned meshes: keep them skinned with their animations, or convert them to static meshes.
   - Prefabs: none, one per mesh/material combination, or (experimental) one per original Blueprint.
4. Click export and wait. Large levels can take a long time.

## Step 5: Open the exported project in Unity (video 6:02)

1. In Unity Hub, click **Add → Add project from disk** and choose the Unity project called UnrealToUnity located in the Users/Shared/ folder. All the exports will be there from now on. When you do a new install of Unreal, you may need to delete it though.
2. Wait for the first import. It compiles shaders and imports every FBX, so it can take a while.
3. Open the scene the exporter created and check it in Play mode.
4. If you used the experimental terrain export, run **UnrealToUnity → ImportTerrainHeightmapAndGrass**. If you kept foliage as instances, run **UnrealToUnity → MoveTreeDataToTerrain**.
5. Expect some clean-up. The directional light might be missing, light intensities will be off and materials won't match Unreal exactly; adjust post-processing as well.

## Workflows by asset type

Each type of content has its own export options. Choose them in Step 4, and run the Unity-side commands, where there are any, in Step 5.

| Content | Options | Notes |
| --- | --- | --- |
| Meshes | One FBX per asset, with geometry for every LOD | Exported automatically |
| Materials and textures | Default: custom shaders that replicate Unreal materials. Alternative: Unity's standard shaders, with or without baking | Run **BakeTextures** before export to keep the look with standard shaders. It adds textures, uses more GPU memory and may duplicate textures |
| Nanite meshes | Original mesh or the coarse (simplified) mesh | Choose the original for full detail |
| Skinned meshes and animations | Keep as skinned meshes or convert to static meshes. Export each actor's assigned animation, or every animation that fits the skeleton |  |
| Collision | All shapes, including convex hulls | Your project or per-mesh collision complexity settings apply |
| Prefabs | None (useful when exporting several scenes), one per mesh/material combination, or one per original Blueprint (experimental) |  |
| Terrain | Recommended: **ConvertLandscapesToStaticMeshes** before export, which keeps materials and textures. Experimental: one Unity terrain per landscape component | For the experimental route, run **UnrealToUnity → ImportTerrainHeightmapAndGrass** in Unity. Materials and textures don't transfer that way |
| Foliage | Convert every instance to a static mesh actor, or export as tree instances | For tree instances, run **UnrealToUnity → MoveTreeDataToTerrain** in Unity. It needs a Unity terrain and runs faster than one object per instance |
| Sounds | Exported as OGG files |  |

## Sample projects

The developer has published these Unreal levels exported to Unity with the plugin. They're useful for seeing what to expect.

- [Victorian Street](https://www.youtube.com/watch?v=GtZAgaklHME)
- [Fantasy Village](https://www.youtube.com/watch?v=M9s67s8ltA0)
- [Modular Seaside Town](https://www.youtube.com/watch?v=3UB7BbQ89W0)
- [Havana](https://www.youtube.com/watch?v=hMwCKEiMUpA)
- [Underground Subway](https://www.youtube.com/watch?v=CRIklte6kYk)
- [1970s New York City Alley](https://www.youtube.com/watch?v=aOcxIXRa5qc)
- [Medieval Town Street](https://www.youtube.com/watch?v=cAzYPqThsB4)

## What doesn't transfer

The following aren't exported: cloth, particle emitters, wind modifiers, subsurface scattering, tessellation, Runtime Virtual Textures, the Grass and Clouds features, Level Sequences, groom assets, and terrain over about 30 million polygons (the FBX exporter crashes). If you get shader compilation errors in Unity, the developer asks you to email him; his address is on the Fab page.

## Sources

- [Unreal to Unity Exporter Tutorial](https://www.youtube.com/watch?v=thGvNU1WH58) (video, Ciprian Stanciu)
- [Unreal To Unity Exporter 2026](https://www.fab.com/listings/6acd4c02-aaad-4169-99c4-df5082f64692) (Fab listing)
- [Exporter for Unreal to Unity](https://assetstore.unity.com/packages/tools/integration/exporter-for-unreal-to-unity-2025-295368) (Unity Asset Store)
- [CiprianStanciu - Unreal To Unity Exporter 2026](https://forums.unrealengine.com/t/ciprianstanciu-unreal-to-unity-exporter-2026/2421724) (Unreal forums)
- [Exporter for Unreal to/for Unity 2026](https://assetstore.unity.com/packages/tools/utilities/exporter-for-unreal-to-for-unity-2026-342498) (Unity Asset Store, 2026 edition)
