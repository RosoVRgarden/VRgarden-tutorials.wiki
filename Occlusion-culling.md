How to set up Unity's built-in occlusion culling, when it helps, and when it can make performance worse.

Based on two videos: [How To Use Occlusion Culling In Unity](https://www.youtube.com/watch?v=DRsGt4OFQvU) by Seta – Level Design (URP and HDRP) and [Why Occlusion Culling Can Hurt Your Game (And How to Fix It)](https://www.youtube.com/watch?v=xnj6yE39tn4) by AnanDEV

---

## What it does

By default Unity draws everything inside the camera's view, even objects hidden behind a wall. **Occlusion culling** skips the objects that other objects hide, like the furniture in a room behind a closed wall.

Unity splits the scene into **cells** during a bake. At runtime it checks which cells the camera can see, and only draws the objects in those cells.

**The cost:** it saves **GPU** time (fewer objects drawn) but adds **CPU** time (working out what is hidden). The baked data also uses disk space and memory.

> Occlusion culling only works on **static** objects. Moving objects (characters, doors, vehicles) can be hidden by static ones, but can't hide anything themselves.

## Step 1 – Mark objects as Occluder or Occludee

Don't simply tick **Static** on everything. Open the **Static** dropdown at the top of the Inspector and choose:

| Flag | Use it for | Meaning |
|---|---|---|
| **Occluder Static** | Big objects: walls, floors, buildings, mountains | Can **hide** other objects |
| **Occludee Static** | Small objects: props, furniture, decoration | Can **be hidden** |
| **Both** | Big objects that can also be hidden: a large statue, walls and floors in interiors | Hides and can be hidden |

- Marking small objects as Occluders wastes CPU time, because Unity checks whether they hide anything.
- A big object with nothing behind it (for example something against an outer wall) only needs **Occludee**.
- Look at objects one by one for the best result. In a large scene this can take an hour or two.
- **Tip:** set the flags on your **prefabs** (small props as Occludee, big pieces as both), then adjust individual instances in the scene.
- **Tip:** for far-away, small buildings, it is often better to disable their renderer and hide the distance with fog.

## Step 3 – Open the Occlusion Culling window

Go to **Window › Rendering › Occlusion Culling**. It has three tabs:

- **Object:** filter and select occluders and occludees, and create **Occlusion Areas**.
- **Bake:** bake settings.
- **Visualization:** test the result with the camera.

## Step 4 – Add Occlusion Areas (optional)

An **Occlusion Area** tells Unity where precision matters most: rooms, corridors and complex interiors.

- Create one with **Create New Occlusion Area** in the Object tab, or add an **Occlusion Area** component to an empty GameObject. Then resize its box.
- Inside the area the cells are small (precise). Outside they are larger, so the bake is faster and the data smaller.
- You can add several areas.
- If culling misbehaves in one place (walls disappearing, objects popping), put an Occlusion Area around it and bake again.

## Step 5 – Bake settings

In the **Bake** tab:

| Setting | What it does | Advice |
|---|---|---|
| **Smallest Occluder** (metres) | Only objects bigger than this can hide others. It also sets the **cell size**. | Smaller means more precise but more data. If 1 m pillars should hide things, set it below 1. |
| **Smallest Hole** (metres) | Gaps smaller than this are treated as solid. | Set it larger than a gap to stop Unity drawing what's seen through it; smaller to keep it visible. |
| **Backface Threshold** (%) | How much of an object's back faces is taken into account. | Leave at **100** unless you need to shrink the data in a very complex scene. Test carefully if you see inside objects (lifts, rooms). |

Click **Bake**.

**Check the cells:** after baking, the scene shows the cells as boxes. If they are very large, **Smallest Occluder** is too high. Lower it and bake again, so the cells divide the level into many small chunks.

## Step 6 – Check with Visualization

Keep the **Visualization** tab open and select the camera. Even in the Scene view you can see objects disappear as the camera turns.

- **Camera Volumes:** where occlusion data exists (yellow), with the cells (grey).
- **Visibility Lines:** what the selected camera can see (green).
- **Portals:** the connections between cells.

## Step 7 – Doors with Occlusion Portals

An **Occlusion Portal** is a box that can be **open** (you can see through) or **closed** (it hides what's behind it). It is a fixed, on/off occluder, ideal for doors.

1. Create an empty GameObject and add **Occlusion Portal**.
2. Place it in the doorway and fit its box to the opening.
3. Open or close it from the door's script when the door opens and shuts (set the portal's `open` property).

## Step 8 – Playtest and profile again

- Walk through the whole level and look for objects that wrongly disappear or still render. Pay special attention to **lighting**: culling can behave oddly with mixed lights.
- Fix problems with Occlusion Areas or different bake settings, then bake again.
- **Profile again** to confirm it really is faster.

---

## When to use it, and when not to

**It works well:**
- Architecture interiors are a good case for occlusion culling. Open nature scenes usually aren't.
- Indoors with many rooms and corridors: buildings, dungeons, offices.
- Streets between tall buildings, canyons, alleys.
- Levels split into distinct zones.
- In short: a mostly static scene with big occluding geometry, where the camera is usually enclosed.

**Avoid it, or test carefully:**
- Open landscapes with few occluders.
- Projects with a tight CPU budget, such as mobile or standalone VR headsets.
- Scenes where almost everything is visible all the time: there is little to gain, and the CPU cost and data remain.

**Known drawbacks:**
- **Unpredictable culling:** with complex or modular geometry, objects may stay visible when they should be hidden, or worse, disappear when they are visible.
- **Resource cost:** large occlusion data uses disk space and memory, and can slow loading.

## Ressources

See also **[Advanced Culling System 2](https://assetstore.unity.com/packages/tools/utilities/advanced-culling-system-2-complete-optimization-solution-272830?srsltid=AY6E961WyiUdiO8wrk3Xj68_r0CVfTlFtfkoEvzJYDTKc1vH7mZpyP2o)** (Finishing page), which can cull moving objects, lights and particles.
