A step-by-step guide to Unity 6’s **GPU Resident Drawer**, with the VRgarden helper tool **Tools › Performance › GPU Resident Drawer**. Based on SpeedTutor’s video *GPU Resident Drawer In Unity 6 (Improve CPU performance)* and Unity’s manual.

## 1. What it does

Every object Unity draws costs the **processor (CPU)** a “draw call”. A scene full of trees, plants, chairs or bricks can have thousands of them, and the processor becomes the bottleneck.

The GPU Resident Drawer lets the **graphics card (GPU)** group objects that **share the same mesh** and draw them together (GPU instancing). Fewer draw calls means the processor has more time, and the frame rate can go up. In the video, a large scene went from about 3,000 to 2,000 batches and gained about 20 frames per second.

It comes with **GPU Occlusion Culling**: the graphics card skips objects hidden behind others, such as everything behind a wall.

## 2. When to use it, and when not

**It helps when:**

- the scene is large, with many objects;
- many objects use the same mesh (a forest, a field of plants, rows of chairs, a facade with repeated windows);
- the processor is the bottleneck (the FBX Optimiser or the Profiler shows a high CPU time).

**Be careful because:**

- it adds a little work for the graphics card. In VR the graphics card is often already the limit, so a heavy scene can become **slower**;
- builds take longer, because Unity includes more shader versions;
- with very heavy models it can run out of graphics memory. A student with a 2-million-triangle model **crashed** this way (“Unrecoverable GPU device error”).

The rule: **back up, turn it on, measure, and keep it only if it helps.**

## 3. Back up first

1. Open **Tools › Performance › GPU Resident Drawer**.
2. In **1. Render Pipeline Asset and backup**, check the asset is **PC\_RPAsset (in use)**.
3. Press **Back up PC\_RPAsset now**.

The backup goes into a folder called **RenderPipelineBackups**, next to the Assets folder, with the date and time in its name. It holds `PC_RPAsset.asset` and `PC_Renderer.asset`. The tool also backs up by itself the first time you turn the GPU Resident Drawer on.

To go back, press **Restore** next to a backup.

**If Unity crashes and won’t open:** close Unity, open the newest folder in **RenderPipelineBackups**, and copy `PC_RPAsset.asset` (and `PC_Renderer.asset`) into **Assets/Settings**, replacing the files there. Then open the project again.

## 4. Turn it on

In **2. GPU Resident Drawer**, press **On (Instanced Drawing)**. Below it, **What it needs** must be green:

| Setting | Needs | Where it is in Unity |
| --- | --- | --- |
| SRP Batcher | on | PC\_RPAsset › Rendering |
| Rendering Path | Forward+ | PC\_Renderer › Rendering |
| BatchRendererGroup Variants | Keep All | Project Settings › Graphics › Shader Stripping |

Press **Fix** next to anything red. Without **Keep All**, objects can be missing in a build.

By hand, the main switch is in **Edit › Project Settings › Quality**: select the Render Pipeline Asset, open **Rendering**, and set **GPU Resident Drawer** to **Instanced Drawing**.

## 5. Options

In **3. Options**, each one can be ticked or unticked:

- **GPU Occlusion Culling:** skips hidden objects. It works best when many objects hide each other (walls, buildings, dense vegetation). In the video, the triangles dropped from 6 million to 3 million.
- **Static Batching:** the older way of grouping static objects. **Off** is recommended with the GPU Resident Drawer.
- **Depth Priming:** draws depth first, so hidden pixels aren’t painted twice. Unity recommends it with Forward+.
- **Fixed Lightmap Size** and **Use Mipmap Limits** (lighting of the open scene): the video ticks Fixed Lightmap Size and unticks Use Mipmap Limits so the lightmaps group better. **Bake the lighting again** after changing them.

## 6. Leave some objects out

If an object looks wrong or causes problems, it can be drawn the usual way:

1. Select it in the Hierarchy.
2. In **4. Leave objects out**, keep **Also their children** ticked for a whole model.
3. Press **Leave out the selected objects**.

This adds a **Disallow GPU Driven Rendering** component. The list below the button shows every object left out; **Include** takes it back.

## 7. Check that it helps

Always compare **before and after**, in Play mode, from the same place in the scene.

- FBX **Optimiser › Measure:** compare batches and frame time.
- **Frame Debugger** (Window › Analysis): objects drawn by the GPU Resident Drawer appear as **Hybrid Batch Group**.
- **Rendering Debugger** (Window › Analysis) › **GPU Resident Drawer** › **Occlusion Test Overlay:** a heat map. **Red** means many objects hidden (good), **blue** means few.
- In the headset: if the frame rate drops, or the image judders, turn it **off**.

## 8. If something goes wrong

| Problem | What to do |
| --- | --- |
| Some objects disappear in the build | BatchRendererGroup Variants must be **Keep All** (Fix in section 2) |
| An object looks wrong | Leave it out (section 6) |
| The scene is slower in VR | Turn it off: the graphics card is the limit, not the processor |
| Unity crashes with a GPU error | Restore a backup (section 3), then reduce the heavy models |
| Unity won’t open at all | Copy the backup files by hand (section 3), or open `Assets/Settings/PC_RPAsset.asset` in a text editor and change `m_GPUResidentDrawerMode: 1` to `0` |

## Sources

- SpeedTutor, *GPU Resident Drawer In Unity 6 (Improve CPU performance)*, YouTube: https://www.youtube.com/watch?v=x7HgRwEynFw
- Unity Manual, *GPU Resident Drawer* (Unity 6.3): https://docs.unity3d.com/6000.3/Documentation/Manual/urp/gpu-resident-drawer.html
- Unity Manual, *GPU Resident Drawer performance considerations*: https://docs.unity3d.com/Manual/urp/gpu-resident-drawer-performance.html
