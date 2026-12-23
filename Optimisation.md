# Unity optimisation techniques and tools

This page groups optimisation techniques into eight strategies to gain speed with your projects. Each strategy lists Unity's built-in tools first, followed by the matching assets in the VRgarden library. Many of these tools come from New Game Studio, so watch [this tutorial](https://www.youtube.com/watch?v=han6RdRcxrQ) their advantages and how to integrate them together. Among these tools, I particularly recommend [Super Level Optimizer 2](https://assetstore.unity.com/packages/tools/utilities/super-level-optimizer-2-319098) to reduce draw calls, and [Magic LOD Burst Mesh Optimizer](https://assetstore.unity.com/packages/tools/utilities/magic-lod-burst-mesh-optimizer-402168) to reduce the number of polygons in your meshes. I also recommend reading the [[vocabulary for optimisation]] to get a better understanding of the content.

## 1. Profile first

Check that you actually need it before setting anything up.

1. Open the [Profiler](https://www.youtube.com/watch?v=xjsqv8nj0cw) (**Window › Analysis › Profiler**, or Ctrl+7), press **Record** and play. Also check further presentations of [Profiling for Unity 6](https://www.youtube.com/watch?v=_cV1B2hqXGI).
2. Check whether frames take longer than your target. For example, in VR, you should aim between 60 fps (16.6 ms) and 90 fps (11 ms).
3. See whether the **CPU** or the **GPU** is the bottleneck.

<p align="left"><img src="images/structure_of_a_frame.jpg"/></p>

Tools in Unity: [Stats (game view)](https://docs.unity.com/en-us/engine/6000.6/manual/analysis/graphics-performance-profiling/profiling/rendering-statistics), [Profiler (press record)](https://docs.unity.com/en-us/engine/6000.3/manual/analysis/profiler), [Frame Debugger](https://www.youtube.com/watch?v=4N8GxCeolzM), [Rendering Debugger](https://www.youtube.com/watch?v=trdeAq3WPkQ&t=470s), [Memory Profiler](https://www.youtube.com/watch?v=Uuzd39AjFWQ), [Project Auditor](https://docs.unity3d.com/Packages/com.unity.project-auditor@3.2/manual/index.html).
<p>

**VRgarden:** [Auto VR Optimizer](https://assetstore.unity.com/packages/tools/utilities/auto-vr-optimizer-318687) scans your project settings, scenes and files for common VR performance problems and lists them as "tickets". You can read each one and fix most of them in one click.

> Don't rely on the **Stats** window alone: it doesn't show what is using the CPU or GPU.
> Slowdown can come from real-time shadows, for example and baking the lights is the easiest way to fix it.

## 2. Don't draw it (culling)

Mainly saves CPU and GPU.

Culling skips objects outside the camera's view is automatic, it's called distance culling and uses per-layer cull distances and the camera far plane (camera object). [[Occlusion culling]] is a specific technique to skips objects hidden behind other objects needs to be activated. Occlusion culling only helps when the GPU is too busy drawing objects. Specifically, when you have many similar objects such as trees in a forest, use [GPU occlusion culling](https://docs.unity.com/en-us/engine/6000.0/manual/analysis/graphics-performance-profiling/in-urp/gpu-culling) instead. Light and shadow culling limits how far lights and shadows reach. Streaming loads only the part of the world near the player (World Streamer, additive scenes). 

> **Unity:** Frustum Culling (skips outside the camera's viewable area), Occlusion Culling (Window → Rendering), GPU Occlusion Culling ([[GPU Resident Drawer]]). Also check the SRP Batcher (in the URP Asset), Light/Shadow distance (in the URP Asset) and the camera far plane (Camera)
<p>

> **VRgarden:** URP Batch & Resident Doctor Pro (Diagnose & 1-click fix URP SRP Batcher breaks), Advanced Culling System 2, MeshFusion, Meshfusion + Culling Integration, World Streamer 2 for large worlds.

## 3. Draw a cheaper version (level of details)

Mainly saves GPU vertex work. See the [[LOD]] page.

LOD: lower-poly versions of a mesh at a distance (Mantis, AutoLOD).
Impostors and billboards: flat cards that stand in for distant 3D objects (Starasgames Impostors, TVE).
HLOD (hierarchical LOD): whole clusters of objects replaced by one simplified mesh at a distance.
Mesh decimation and cleanup: fewer triangles overall (MeshKit).
Normal maps: carry surface detail in a texture instead of in geometry.

> **Unity:** Mesh LOD generator in Unity 6 (on import), LOD Group component with LOD Cross-fade (when you have your own LOD's).
<p>

> **VRgarden:** [Magic LOD Burst Mesh Optimizer](https://www.youtube.com/watch?v=jVGCbSDgd2U&t=63s), Mantis LOD Editor, AutoLOD, The Visual Engine (vegetation LODs and impostors).

## 4. Draw things together (batching)

Mainly saves CPU and draw calls. See the [[Draw Calls]] page for more details. Batching is grouping meshes together to reduce the draw calls. Use Static batching, GPU instancing, the SRP Batcher and the GPU Resident Drawer. Texture atlases and shared materials, so that objects can actually be batched together.

Note: Unity uses additional GPU memory to store the combined meshes, even if the meshes are the same. For example, marking trees as static in a dense forest environment can have a large impact on memory. If static batching uses too much memory, combine meshes manually instead. Use **Super Level Optimizer 2** (static objects), MeshFusion Pro (dynamic objects), Mesh Baker (combining plus texture atlases), Infini GRASS GPU Vegetation (instanced grass).

Learn what is [combining Meshes](https://www.youtube.com/watch?v=K-zw3QFaTqg) and check [Super Level Optimizer 2 tutorial](https://www.youtube.com/watch?v=i8dm_GRHuIQ) which allows you to work on meshes and texture atlases. 

## 5. Compute it once (precomputation)

Saves GPU and CPU at runtime.

Lightmaps (Bakery), light probes and reflection probes baked instead of updated in real time.
Baked ambient occlusion and vertex colours instead of screen-space effects.
Baked animation or physics: pre-recorded instead of simulated.

> **Unity:** Lightmapping (Progressive GPU lightmapper), Light Probes, Reflection Probes set to Baked, Adaptive Probe Volumes (Unity 6), and Animation baking at import. 
<p>

> **VRgarden:** Bakery and Bakery Real-Time Preview, Magic Light Probes (automatic probe placement), Receive GI Switcher (sets which prefabs contribute to or receive GI), AnimFuse (animation baking).

## 6. Make each pixel cheaper (shading and fill rate)

Mainly saves GPU pixel work, and matters a lot in VR.

Simpler shaders, fewer texture samples, and fewer shader variants.
Avoiding overdraw: fewer transparent layers, and opaque cutout instead of alpha blending for foliage.
Post-processing budget: drop or downgrade bloom, SSAO, depth of field and similar effects.
Render scale, dynamic resolution and foveated rendering in VR.
MSAA rather than heavy post-process anti-aliasing, which is the usual choice in VR.

> **Unity:** URP asset settings (Render Scale, MSAA, HDR off if unused, fewer shadow cascades), the Rendering Debugger in Overdraw mode, Shader Graph with simple shaders, Shader variant stripping, Foveated Rendering (OpenXR, if your headset supports it), and the URP Volume to limit post-processing.
<p>

> **VRgarden:** Amplify Shader Editor and ShaderGraph Essentials for writing lean custom shaders, Atmospheric Height Fog (built for VR, much cheaper than volumetric fog), FXAA.<br>

**Watch out for the expensive effects:** Radiant GI, Amplify Occlusion, volumetric lighting, and the Glass Shader (transparent, so overdraw). Use them sparingly in VR.<br>

## 7. Use less memory (data)

Saves memory, VRAM and loading time.

Texture compression, mipmaps and a sensible maximum texture size.
Mesh compression, stripping unused vertex data, and turning off Read/Write on meshes.
Audio compression and streaming settings.
Addressables to load and unload assets on demand.

> **Unity:** Texture import settings (Max Size, compression format, mipmaps), mesh import (Mesh Compression, Read/Write off, Optimize Mesh Data), Audio import (Compressed In Memory / Streaming). 
<p>

> **VRgarden:** Asset Cleaner PRO and Maintainer 2 to find and remove unused assets.<br>

## 8. Run less code (CPU logic)

Saves CPU outside rendering.

Object pooling instead of Instantiate/Destroy, and avoiding per-frame memory allocations.
Fewer or cheaper Update calls, and physics simplification (simple colliders, a lower fixed timestep).
Jobs, Burst and DOTS to spread work across multiple cores.
Animation culling: don't animate what nobody can see.

> **Unity:** the Profiler (CPU, Physics, GC Alloc columns), the built-in `ObjectPool<T>`, Jobs + Burst, the Animator's Culling Mode set to "Cull Completely", physics settings (Fixed Timestep, Layer Collision Matrix, simple colliders), and Entities/DOTS for very large counts. 
<p>

> **VRgarden:** Audio Manager Pro (includes pooling). For animation, Animancer Pro is lighter than complex Animator controllers. Obi simulations can run on the GPU to free up the CPU.<br>

## Conclusion

Often, you will need to overlap different solutions. The biggest gains usually come from combining families on the same objects: a tree with LOD, then an impostor at a distance, then culled entirely beyond that and  instancing throughout when they are visible in quantity. Simplifying an object (3) doesn't reduce draw calls unless it's paired with batching or culling, which is why LOD alone often disappoints when draw calls are the problem.

## VRgarden Tools
[Super Level Optimizer 2](https://assetstore.unity.com/packages/tools/utilities/super-level-optimizer-2-319098?srsltid=AY6E960LYQNJ5AuXrLeaoQTDbUQmYjT0mWA-sA9F4A11vkjAODUr7plH): Reduce Draw Calls by combining objects and materials —

[MeshFusion Pro: Ultimate Optimization Tool](https://assetstore.unity.com/packages/slug/255560):
Combines many small objects into a few bigger meshes, so Unity has far fewer objects to draw (fewer draw calls). Useful for scenes full of props, furniture or modular pieces.

[Advanced Culling System 2](https://assetstore.unity.com/packages/slug/272830):
Hides everything the camera cannot see, such as objects behind walls or outside the view, so Unity does not waste time drawing them. Works with meshes, LOD Groups, lights and custom objects.

[MeshFusion & Advanced Culling Integration](https://assetstore.unity.com/packages/slug/346852):
An add-on that makes MeshFusion Pro and Advanced Culling System 2 work together, so combined meshes can still be hidden when they are out of view.

## Ressources
[Unity Optimisation](https://docs.unity.com/en-us/engine/6000.3/manual/analysis)<br>
[Unity Optimization: Complete Mesh Combining Tutorial](https://www.youtube.com/watch?v=han6RdRcxrQ)<br>
[MeshFusion & Advanced Culling Integration Add-on](https://assetstore.unity.com/packages/tools/utilities/meshfusion-advanced-culling-integration-add-on-346852)<br>

## Manuals
[Magic LOD: Burst Mesh Optimizer](https://drive.google.com/file/d/1maKc7BArWcWv6Z6iddxw4lRTMJ6s72c-/view?usp=sharing)
[Advanced Culling System 2](https://drive.google.com/file/d/1vMvU_tj8LRboMIuC1k8BFGMXRIJKLF5L/view?usp=sharing)
