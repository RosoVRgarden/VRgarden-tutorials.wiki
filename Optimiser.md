# Optimiser: how to read your scene's data

A VR headset must show a new image **72–120 times per second, for each eye**. If the computer can't keep up, the image stutters and people feel sick. The **Optimiser** tells you how heavy your scene is, which part is the problem, and what to do about it.

Open it: **Tools › VRgarden › Optimiser** (or right-click an FBX › **VRgarden › Optimiser**). Each line has a dot: 🟢 fine · 🔵 info · 🟠 check · 🔴 problem. **Hover over a line** for the explanation.

---

## Step 1 – Measure the scene

Make sure the **Game view** is visible, then press **Measure** (line *In Play*). Unity plays the scene for about 3 seconds, reads what the camera really draws, and stops by itself. The time of the measurement appears in brackets: *In Play (14:48)*.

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

**Too high?** Find the heavy objects (Step 3), give them LODs, or use lighter models.

### Draw calls – work for the CPU

A draw call is the CPU asking the GPU to draw one object with one material. An object with 3 materials costs 3 draw calls. Many small objects can slow the scene even with few triangles.

| | Fine | Heavy |
|---|---|---|
| PCVR | under 1,000 | over 2,000 |
| Standalone Quest | under 100–200 | over 300 |

- **Batches**: draw calls that Unity managed to group together.
- **SetPass**: changes of material or shader – the most expensive part.

**Too high?** Use fewer materials, share the same material between objects, tick **Static** on objects that don't move (Unity can batch them), turn on the **GPU Resident Drawer** (checklist step 5).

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

- **Heaviest**: the objects with **5,000 triangles or more**. If the line isn't there, no object is that heavy. 🎉
- **Without LOD**: heavy objects that have **no levels of detail**. 🟠 from 5 k triangles, critical from 20 k. **Select** them to see where they are.

Select one of them in the Hierarchy: the Optimiser now shows **its model** below.

## Step 4 – Read the model (Level of detail)

- **This model**: how many copies are in the scene and their share of all triangles. *2 copies · 4.7 k triangles (21 % of the scene)* means this model is about a fifth of the scene's work.
- **Mesh LOD / LOD Group**: the model already has levels, e.g. *1,296 → 704 → 383*: far away, Unity draws the lighter versions.
- **LOD: None**: no levels. Press **Open** to read the LOD tutorial.

## Step 5 – Decide with the checklist

Line **3. LOD need** tells you if the model needs LODs:

| Triangles per copy | Need |
|---|---|
| under 1,000 | not worth it |
| 1,000 – 5,000 | only if there are **many copies** (10 or more) |
| 5,000 – 20,000 | recommended |
| over 20,000 | critical |

Always **multiply by the copies**: 40 chairs × 3,000 triangles = 120,000.

If it's needed, follow the checklist from top to bottom: **2. Generate Mesh LODs** (press **Fix**), then **5–7** once for the whole project so the levels **fade** instead of "popping".

---

## Example: reading the VRgarden scene

| Line | Value | Meaning |
|---|---|---|
| Triangles (on screen) | 23.8 k | 🟢 very light (limit 1–2 M) |
| Draw calls | 156 · 51 SetPass | 🟢 the CPU has little to do |
| Shadow casters | 70 | 🟢 only the sun casts realtime shadows |
| Texture memory | 67 MB | 🟢 |
| Without LOD | none over 5 k | 🟢 no model needs LODs yet |

➡ The scene has plenty of room: you can add detailed models. Measure again after adding them.

> The values come from the Game view in the Editor. Always check the frame rate in the headset too.
