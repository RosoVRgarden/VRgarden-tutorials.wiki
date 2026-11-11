# Swimming: set up your own water

VRgarden can make the player **swim** (breaststroke with the controllers) in any water you add to your scene: a pond, a pool, a river, or a water asset such as KWS. You don't need to write any code. You only need an invisible **water volume** with the right **tag**.

## How it works

- Swimming starts when the player's body is **inside a trigger collider tagged `water`**.
- In the water, **gravity and jumping are switched off**. The player swims by holding **both grips** and pulling the controllers back (like breaststroke). Releasing the grips brings the hands forward without moving back.
- The player's chest stays just **below the water surface**, so the head floats above it.
- The user quits the water by pressing the 'A' button (jump) so gravity and jumping come back.

The swimming script is in the scene: **XR Origin › Locomotion › Swim** as a Locomotion Provider. 

## Step 1 – Place the water surface

This is what the player **sees**: a Plane with a water material, or the surface of a water asset (KWS, etc.).

1. Put the surface at the height you want the water to be (for example **Y = 0**).
2. **Remove or disable its collider** (Mesh Collider), or tick *Is Trigger*. 
Note: a solid collider on the surface makes the player **walk on the water**.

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

In the water, **jumping is off**, and the player floats just below the surface. To get out, give them **a way up**:

- a **ramp or stairs** from under the water up to the floor (the player swims onto it and walks out), or
- a **ladder** with *Climb Interactable* (like the ladder in VRgarden).

Note: also put a **solid bottom** (a floor with a collider) under the water volume. Without it, a player who swims down out of the volume falls forever.

## Step 6 – Test

1. Select **Scene Status (select me)**: in **Locomotion**, *Swim* should show **"Both grips; in Water"**.
2. Press **Play** with the headset, walk into the water, hold both grips and pull.

## Settings (Swim Locomotion Provider)

| Setting | What it does | Default |
|---|---|---|
| **Water Tag** | Tag of the water volumes | `water` |
| **Water Volume** | Optional extra volume that isn't tagged | empty |
| **Stay Below Surface** | Keeps the chest just under the surface | on |
| **Surface Margin** | How far below the surface (m) | 0.05 |
| **Stroke Power** | How much hand speed becomes swim speed | 1.5 |
| **Min Hand Speed** | Slower hand movements are ignored (m/s) | 0.4 |
| **Max Swim Speed** | Top speed (m/s) | 3 |
| **Water Drag** | Higher = you glide less after a stroke | 1.2 |
| **Buoyancy** | + floats up, − sinks, 0 = neutral | 0 |
| **Allow Vertical Swimming** | Swim up and down, not only flat | on |
| **Disable Joystick In Water** | No joystick movement while swimming | off |

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| I walk on the water | The surface has a solid collider | Remove its collider, or tick *Is Trigger* |
| Nothing happens in the water | Volume not tagged `water`, or *Is Trigger* is off | Check Step 2 and Step 3 |
| Swimming starts too late or too early | The volume's top is not at the surface | Put the top face at the surface height |
| I can't get out | No ramp, stairs or ladder | Add one (Step 5) |
| I fall through the bottom | Nothing solid under the volume | Add a floor with a collider under it |
| The water asset looks wrong (KWS…) | Opaque/Depth Texture off | Scene Status › Camera shows what to turn on |
