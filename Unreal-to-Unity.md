# Exporting an Unreal level to Unity with UnrealToUnity

UnrealToUnity is a paid Unreal plugin by Ciprian Stanciu. It exports a whole Unreal level as a ready-made Unity project, including meshes with LODs, collision, materials, textures, lights, decals, skinned meshes, animations and object placement.

This tutorial follows the developer's video, [Unreal to Unity Exporter Tutorial](https://www.youtube.com/watch?v=thGvNU1WH58) (January 2021, recorded with UE 4.26). The steps have been updated for UE 5.x and the plugin's current version. The menu names come from the plugin's documentation, not from the video's narration, so check them against the video while you work.

## Before you start

| You need | Version |
| --- | --- |
| Unreal Engine | 4.27 or 5.0–5.8, on Windows or macOS |
| Unity, URP or HDRP | 2021.2.7 or newer (URP/HDRP 11.0 or newer) |
| The plugin | [Unity Asset Store](https://assetstore.unity.com/packages/tools/integration/exporter-for-unreal-to-unity-2025-295368) or Gumroad (about US$60 on the Asset Store) |

Decide on your Unity render pipeline (Built-in, URP or HDRP) before you export, because the export options depend on it. Large levels need a lot of GPU memory: the developer warns that GPUs with about 8 GB can crash.

## Step 1: Create or open the Unreal project (video 0:00)

1. Open the Unreal project that holds the level you want to move, or create a new one from a template to practise on.
2. Open the level you want to export. The plugin exports the level that is currently open.
3. Note whether the level has a landscape or foliage, because Step 4 needs extra preparation for them. Later you'll run the plugin's **ConvertLandscapesToStaticMeshes** option there. This keeps the terrain's materials and textures. If it has foliage, either convert the instances to static mesh actors or plan to use the Unity terrain workflow in Step 5.

## Step 2: Install the plugin (video 2:25)

The video copies the plugin into the project by hand. With UE 5, there are two ways to install it:

- **From Fab:** open the Epic Games Launcher, go to **Fab Library**, find *Unreal To Unity Exporter* and click **Install to Engine**. Choose your engine version, for example 5.8.
- **From a Gumroad zip:** close the editor. Create a `Plugins` folder next to your `.uproject` file if there isn't one, and unzip the plugin folder into it.

Use the plugin build that matches your exact engine version. A build made for another version won't load.

## Step 3: Open the project with the plugin enabled (video 3:30)

1. Open the project. If you installed into the project's `Plugins` folder, the editor may ask to rebuild modules. Click **Yes**. On a Mac, this needs a working Xcode (see the Mac install tutorial).
2. Go to **Edit → Plugins**, search for *UnrealToUnity*, make sure it's enabled, and restart the editor if it asks.
3. Find the plugin's controls in the level editor. In the video they're on the toolbar, but their location varies between versions.

## Step 4: Export the level (video 5:35)

1. **Prepare the level.** If it has a landscape, run **ConvertLandscapesToStaticMeshes**. For foliage, convert the instances to static mesh actors, or keep them as instances and use the terrain workflow in Step 5.
2. **Start the export** from the plugin's controls and choose an output folder for the Unity project.
3. **Set the export options:**
   - **Render pipeline:** Built-in, URP or HDRP, to match your Unity project.
   - **Materials:** the default custom shaders come closest to the Unreal look. Use **BakeTextures** if you'd rather have Unity's standard shaders, at the cost of more textures and GPU memory.
   - **Nanite meshes:** export the full-detail mesh, not the coarse (simplified) one, unless you need a lighter scene.
   - **Skinned meshes:** keep them skinned with their animations, or convert them to static meshes.
   - **Prefabs:** none, one per mesh/material combination, or (experimental) one per original Blueprint.
4. Click export and wait. Large levels can take a long time.

## Step 5: Open the exported project in Unity (video 6:02)

1. In Unity Hub, click **Add → Add project from disk** and choose the exported folder. Open it with a Unity version that supports your pipeline.
2. Wait for the first import. It compiles shaders and imports every FBX, so it can take a while.
3. Open the scene the exporter created and check it in Play mode.
4. If you used the experimental terrain export, run **UnrealToUnity → ImportTerrainHeightmapAndGrass**. If you kept foliage as instances, run **UnrealToUnity → MoveTreeDataToTerrain**.
5. Expect some clean-up. Light intensities and some materials won't match Unreal exactly, so adjust lighting and post-processing by eye.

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
