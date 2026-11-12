# Swimming: set up your own water

VRgarden can make the player **swim** (breaststroke with the controllers) in any water you add to your scene: a pond, a pool, a river, or a water asset such as KWS. You don't need to write any code. You only need an invisible **water volume** with the right **tag**.

## How it works

- Swimming starts when the player's body is **inside a trigger collider tagged `water`**.
- In the water, **gravity and jumping switch off**. The player swims by holding **both grips** and pulling the controllers back (like breaststroke). Releasing the grips brings the hands forward without moving back.
- The player's body stays **below the water surface**, so only the head floats above it.
- To **get out**, press **A or X** (Quest) or a **trackpad** (Vive), with either hand: the player swims by themselves to the nearest ground tagged **`surface`** and steps out onto it.
- When the body leaves the volume, gravity and jumping come back.

The swimming script is already in the scene: **XR Origin › Locomotion › Swim** (*Swim Locomotion Provider*).

## Step 1 – Place the water surface

This is what the player **sees**: a Plane with a water material, or the surface of a water asset (KWS, etc.).

1. Put the surface at the height you want the water to be (for example **Y = 0**).
2. **Remove or disable its collider** (Mesh Collider), or tick *Is Trigger*. A solid collider on the surface makes the player **walk on the water**.

## Step 2 – Create the water volume

This is what the swimming script **detects**. The player never sees it.

1. **GameObject › 3D Object › Cube**. Name it `Water Volume`.
2. Scale and move it so that:
   - its **top face is exactly at the water surface** (same Y as Step 1);
   - it **covers the whole water area**;
   - it is **deep enough** for the body (2–4 m is fine).

   *Example: surface at Y = 0, depth 4 m → Position Y = −2, Scale Y = 4.*
3. In the **Box Collider**, tick **Is Trigger** ✔.
4. **Untick the Mesh Renderer** (or remove it), so the cube is invisible.

## Step 3 – Tag it `water`

1. Select `Water Volume`.
2. At the top of the Inspector, open **Tag** and choose **`water`**.
3. If `water` is not in the list: **Tag › Add Tag… › +**, type `water` (lower case), save, then select it.

That's all for swimming. The script finds every object tagged `water` by itself, so you can have **several water areas** in one scene.

## Step 4 – Let the player get in

The player must be able to reach the water:

- **From an edge:** leave an opening in the floor, or end the floor at the water. The player walks off the edge, falls in, and starts swimming.
- **By stairs or a ramp** going down into the water.

## Step 5 – Let the player get out

In the water, **jumping is off**. The easiest way out is the **exit button**:

1. Tag the ground around the water **`surface`** (the floor, a jetty, the shore). It needs a **collider** that is not a trigger. If you already set up the boat, this is the same tag.
2. In VR, press **A or X** (Quest) or a **trackpad** (Vive), with either hand. The player glides to the nearest `surface` (with a smooth start and stop) and is placed about 60 cm onto it, standing.

A floor **under** the water is never used as a way out, even if it is tagged `surface`.

You can also give the player a way up without the button:

- a **ramp or stairs** from under the water up to the floor (the player swims onto it and walks out), or
- a **ladder** with *Climb Interactable* (like the ladder in VRgarden).

Also put a **solid bottom** (a floor with a collider) under the water volume. Without it, a player who swims down out of the volume falls forever.

## Step 6 – Test

1. Select **Scene Status (select me)**: in **Locomotion**, *Swim* should show **"Both grips; in Water; A/X = get out"**.
2. Press **Play** with the headset, walk into the water, hold both grips and pull. Press **A** or **X** to get out.

## Settings (Swim Locomotion Provider)

| Setting | What it does | Default |
|---|---|---|
| **Water Tag** | Tag of the water volumes | `water` |
| **Water Volume** | Optional extra volume that isn't tagged | empty |
| **Stay Below Surface** | Keeps the body under the surface | on |
| **Surface Margin** | How far the middle of the body stays below the surface (m). Higher = head lower in the water | 0.25 |
| **Surface Tag** | Tag of the ground you get out onto | `surface` |
| **Exit Input** | Button to get out | A or X (Quest), either trackpad (Vive) |
| **Exit Speed** | Speed of the automatic swim to the shore (m/s) | 1 |
| **Exit Ease In Time / Ease Out Distance** | Smooth start and stop | 0.5 s / 0.4 m |
| **Step In Distance** | How far onto the shore you are placed | 0.6 m |
| **Max Shore Search** | How far the shore is searched for | 50 m |
| **Stroke Power** | How much hand speed becomes swim speed | 1.5 |
| **Min Hand Speed** | Slower hand movements are ignored (m/s) | 0.4 |
| **Max Swim Speed** | Top speed (m/s) | 3 |
| **Water Drag** | Higher = you glide less after a stroke | 1.2 |
| **Buoyancy** | + floats up, − sinks, 0 = neutral | 1.5 |
| **Allow Vertical Swimming** | Swim up and down, not only flat | on |
| **Disable Joystick In Water** | No joystick movement while swimming | off |

## Add a boat (optional)

The **Rowing Boat** works on any water tagged `water`:

1. Duplicate **Rowing Boat** (Ctrl+D / Cmd+D) and place it on your water, touching the shore.
2. Tag the ground where the player gets out **`surface`** (a floor, a jetty…).
3. In VR: walk into the boat, take both oars (both grips), row by pulling; press **A or X** (Quest) or a **trackpad** (Vive) to go back to the shore and step out.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| I walk on the water | The surface has a solid collider | Remove its collider, or tick *Is Trigger* |
| Nothing happens in the water | Volume not tagged `water`, or *Is Trigger* is off | Check Step 2 and Step 3 |
| Swimming starts too late or too early | The volume's top is not at the surface | Put the top face at the surface height |
| Pressing A or X does nothing in the water | No ground tagged `surface`, or it has no collider | Tag the shore `surface` and give it a (non-trigger) collider (Step 5) |
| My head is too high / too low in the water | Surface Margin | Raise Surface Margin to sink lower, lower it to float higher |
| I fall through the bottom | Nothing solid under the volume | Add a floor with a collider under it |
| The water asset looks wrong (KWS…) | Opaque/Depth Texture off | Scene Status › Camera shows what to turn on |
