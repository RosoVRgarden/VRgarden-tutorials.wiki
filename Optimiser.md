# Optimiser: how to read your scene's data

A VR headset must show a new image 72–120 times per second for each eye (this is known as the headset’s refresh rate, which ranges from 72 Hz to 120 Hz). If the computer can’t keep up, the image stutters and you may feel sick. Optimising is an important part of the work. The size of your site, the vegetation, the size of your buildings, the textures, the furniture and the characters all count against your performance budget, and your graphics card is either capable of running it or not.


In the tools menu, there are a few tools to help you. One of them is the Optimiser. Find it in **Tools › VRgarden › Optimiser** (or right-click an FBX › **VRgarden › Optimiser**). 

Each line has a dot: 🟢 fine · 🔵 info · 🟠 check · 🔴 problem. **Hover over a line** for the explanation.

---

## Step 1 – Measure the scene

Make sure the **Game view** is visible, then press **Measure**. Unity plays the scene for about 3 seconds, reads what the camera really draws, and stops by itself. The time of the measurement appears in brackets: *In Play (14:48)*.

Measure again after every big change (new models, new lights).

## Step 2 – Read the five key numbers

There are two kinds of work: the **GPU** draws the triangles and pixels, and the **CPU** tells the GPU what to draw. A scene is slow if **either one** has too much to do.

### Triangles – work for the GPU

The surfaces of every model are made of triangles. The more triangles, the more the GPU has to draw.

| | Fine | Heavy |
|---|---|---|
| PCVR | under 1 million | over 2 million |
| Standalone Quest | under 100 k | over 300 k |

- **Triangles (full)**: every visible object at full detail – the worst case.
- **Triangles (on screen)**: what is actually drawn from where the camera stands, shadows included.

**Too high?** Find the heavy objects, give them LOD (Level of Detail).

### Draw calls – work for the CPU

A draw call is the CPU asking the GPU to draw one object with one material. An object with 3 materials costs 3 draw calls. Many small objects can slow the scene even with few triangles.

| | Fine | Heavy |
|---|---|---|
| PCVR | under 1,000 | over 2,000 |
| Standalone Quest | under 100–200 | over 300 |

- **Batches**: draw calls that Unity managed to group together.
- **SetPass**: changes of material or shader – the most expensive part.

**Too high?** Use fewer materials, share the same material between objects, tick **Static** on objects that don't move so Unity can batch them.

### Objects – where draw calls come from

*72 renderers · 16 meshes · 24 materials*: the number of objects and materials in the scene. 24 different materials means at least 24 material changes per frame. Reusing materials keeps this low.

### Shadow casters – extra work for realtime shadows

Every object casting a realtime shadow is drawn **again** into the shadow map: once per cascade for the sun, 6 times for a point light.

| | Fine | Heavy |
|---|---|---|
| PCVR | under 300 | over 1,000 |
| Standalone Quest | under 50–100 | over 200 |

**Too high?** Untick **Cast Shadows** on small or hidden objects, lower the shadow distance or cascades in the URP asset, **bake** lights that don't move.

### Texture memory – video memory

The images used by your materials. If it is full, the computer has to swap textures and the image stutters.

| | Fine | Heavy |
|---|---|---|
| PCVR | under 1 GB | over 2 GB |

**Too high?** Lower **Max Size** on big textures (2048 is usually enough in VR, 1024 for small objects), keep compression on.

## Step 3 – Find the heavy objects

- **Heaviest**: the objects with **5,000 triangles or more**.
- **Without LOD**: heavy objects that have **no levels of detail**. It's an issue when the object is from 5k triangles and becomes critical from 20k. **Select** them to see where they are.

Select one of them in the Hierarchy: the Optimiser now shows **the specific model**.

## Step 4 – Read the model (Level of detail)

- **This model**: how many copies are in the scene and their share of all triangles. *2 copies · 4.7 k triangles (21 % of the scene)* means this model is about a fifth of the scene's work.
- **Mesh LOD / LOD Group**: the model already has LOD, e.g. 1,296 → 704 → 383 (that's 3 LOD). The further away from the model, the less Unity draws.
- **LOD: None**: no levels. Press **Open** to read the LOD tutorial.

## Step 5 – Decide with the checklist

Line **3. LOD need** tells you if the model needs LODs:

| Triangles per copy | Need |
|---|---|
| under 1,000 | not worth it |
| 1,000 – 5,000 | only if there are many copies such as 10 or more) |
| 5,000 – 20,000 | recommended |
| over 20,000 | critical |

Always **multiply by the copies**: 40 chairs × 3,000 triangles = 120,000.

If it's needed, follow the checklist from top to bottom: **2. Generate Mesh LODs** (press **Fix**), then **5–7** once for the whole project so the levels **fade** instead of "popping".

## Other Optimisation tools

### [Advanced Culling System 2](https://assetstore.unity.com/packages/slug/272830)
Hides everything the camera cannot see, such as objects behind walls or outside the view, so Unity does not waste time drawing them. Works with meshes, LOD Groups, lights and custom objects.

### [Auto VR Optimizer](https://assetstore.unity.com/packages/tools/utilities/auto-vr-optimizer-318687)
Scans your project settings, scenes and files for common VR performance problems and lists them as "tickets". You can read each one and fix most of them in one click.

### [Impostors](https://assetstore.unity.com/packages/slug/188562)
Replaces distant objects with impostors: flat pictures of the object that turn to face the camera. A tree or a building far away costs only a few triangles. Works in VR with teleport movement or a steady camera.

### [MeshFusion Pro: Ultimate Optimization Tool](https://assetstore.unity.com/packages/slug/255560)
Combines many small objects into a few bigger meshes, so Unity has far fewer objects to draw (fewer draw calls). Useful for scenes full of props, furniture or modular pieces.

### [MeshFusion & Advanced Culling Integration](https://assetstore.unity.com/packages/slug/346852)
An add-on that makes MeshFusion Pro and Advanced Culling System 2 work together, so combined meshes can still be hidden when they are out of view.

### [Super Level Optimizer 2](https://assetstore.unity.com/packages/slug/319098)
*New Game Studio · Unity 6 · VR*
Combines the meshes and materials of a whole level automatically. Easy to use, but the performance gain is modest.