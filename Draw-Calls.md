# Reducing draw calls in Unity

A draw call is a command sent from the CPU (via a graphics API like DirectX, Vulkan, or Metal) to the GPU telling it what geometry to render and how to render it. In plain terms, the CPU says: "Here is this mesh, with this material and texture—draw it on screen." Even if a mesh is small or simple, preparing and issuing each draw call takes CPU work and can become a performance bottleneck when there are too many of them. The usual order is to measure first, then fix the cheapest causes before reaching for tools.

## 1. Measure before changing anything

- In the Game view, open **Stats**. The number that matters most in URP is **SetPass calls** (how often the shader/material state changes), more than "Batches".
- Use the **Frame Debugger** (Window → Analysis) to see exactly why two draws weren't batched together. It tells you the reason, e.g. "different materials" or "objects affected by different lights".
- Use the **Profiler** to check whether you're limited by the CPU (draw calls) or the GPU (fill rate, shadows). Reducing draw calls only helps if the CPU is the bottleneck.

## 2. How to reduce draw calls

- Combine materials & atlas textures: Merge textures into a texture atlas and reduce the number of separate materials on your assets.
- Use GPU instancing: Draw multiple copies of the same mesh using the same material in a single call (great for foliage, props, or repeated structures).
- Batch or merge meshes: Group static objects that share materials/render states so the engine can submit them together rather than switching states repeatedly.
- Cull what isn't visible: Rely on frustum/occlusion culling and LODs so off-screen or distant objects don't waste draw calls.

## 3. Built-in Unity tricks

- **Single Pass Instanced stereo rendering** (XR Plug-in Management → OpenXR → Render Mode). Multi-pass draws everything twice, once per eye, so check this first.
- **GPU Resident Drawer** (Unity 6). In the URP asset, turn it on and switch the renderer to Forward+. In Graphics settings, set BatchRendererGroup Variants to "Keep All". After that, repeated meshes like plants, chairs and columns are instanced automatically. You can also turn on **GPU Occlusion Culling** alongside it. For architectural scenes this is often the single biggest win.
- **SRP Batcher**: keep it on, and use as few *different shaders* as possible. Many materials that share one shader are cheap; many shaders are expensive.
- **Share materials.** In scripts, `renderer.material` silently makes a copy of the material, so use `sharedMaterial` instead. Texture atlases let several objects share one material.
- **Static batching**: tick *Static* on objects that never move, like buildings and terrain props.
- **Lights and shadows** add hidden draw calls, because every shadow-casting object is drawn again for each light and each cascade. Bake what you can, lower the shadow distance and cascade count, and untick *Cast Shadows* on small props.
- **Culling**: bake Occlusion Culling for interiors, reduce the camera far plane, and add LOD Groups. Terrain trees and details should use *Draw Instanced*.
- Transparent materials (glass, foliage) don't batch well, so use them sparingly.

## 4. Finishing Tools (VRgarden)

[Auto VR Optimizer](https://assetstore.unity.com/packages/tools/utilities/auto-vr-optimizer-318687)
Scans your project settings, scenes and files for common VR performance problems and lists them as "tickets". You can read each one and fix most of them in one click.

[Advanced Culling System 2](https://assetstore.unity.com/packages/slug/272830)
Hides everything the camera cannot see, such as objects behind walls or outside the view, so Unity does not waste time drawing them. Works with meshes, LOD Groups, lights and custom objects.

[MeshFusion Pro: Ultimate Optimization Tool](https://assetstore.unity.com/packages/slug/255560)
Combines many small objects into a few bigger meshes, so Unity has far fewer objects to draw (fewer draw calls). Useful for scenes full of props, furniture or modular pieces.

[MeshFusion & Advanced Culling Integration](https://assetstore.unity.com/packages/slug/346852)
An add-on that makes MeshFusion Pro and Advanced Culling System 2 work together, so combined meshes can still be hidden when they are out of view.

- **The Visual Engine (TVE)**: optimises vegetation, which is usually the biggest draw-call source in VRgarden scenes.
- **Bakery**: baked lighting removes realtime shadow passes, which means fewer draw calls.

Also useful:

- **Mantis LOD Editor** or **AutoLOD** generate LODs. These mostly cut triangles, not draw calls.
- **Mesh Baker** combines meshes and builds texture atlases. **Super Level Optimizer 2** is easy to use but its impact isn't striking.
- **World Streamer 2** is for very large worlds.
