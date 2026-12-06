# Automatic door: set up a door that opens by itself

In VRgarden, the door **opens when the player comes near**, either swinging on its hinges or **sliding sideways** (Option C), and **closes once they have walked through**. If the player turns back while the door is moving, it reverses smoothly. You need no code: only a **door leaf that can move** (on its hinge or sideways), an **animation**, and an invisible **trigger zone** with the *Auto Door* component.

## How it works

```
Door_Animation            ← the door (root, can be moved and rotated)
├── Door                  ← the door leaf: pivot on the hinge, Animator (Door_Auto)
├── Frame                 ← the frame: doesn't move (Static)
└── Door Trigger Zone     ← invisible Box Collider (Is Trigger) + Auto Door
```

1. The player's body (the **XR Origin**, tagged **`Player`**) walks into the **trigger zone**.
2. *Auto Door* plays the door's opening animation **forwards**: the door opens.
3. When the player has left the zone, it waits a moment (*Close Delay*) and plays the **same animation backwards**: the door closes.

The animation only has to **open** the door: closing is the same clip played backwards.

## Option A – Use the VRgarden door

1. In the Hierarchy, select **Direct Interaction › Door_Animation**.
2. Duplicate it (**Ctrl+D** / **Cmd+D**).
3. Move and rotate the copy into your wall opening. Move the **root** (`Door_Animation`).
4. Press **Play** and walk through.

## Option B – Use your own door model

### 1. Check the door model

The door leaf must be a **separate object** (not one mesh with the frame), with its **pivot on the hinge**.

1. Drag your door model into the scene. Name the root object, e.g. `My Door`.
2. Select the door leaf. Press **W** and check the move tool: it must sit on the hinge edge.
4. Give the leaf a **Box Collider** (not a trigger), so the player can't walk through the closed door.
5. Do **not** make the leaf **Static**: it moves. Tick **Static** on the frame and the wall.

### 2. Animate the opening

1. Select the leaf (or `Hinge`).
2. Open **Window › Animation › Animation**, then press **Create**. Save the clip in `Assets/Animations`, e.g. `My Door Open.anim`.
3. Press the red **Record** button.
4. At **0:00**, set the leaf's **Rotation Y** to its closed value (e.g. 0) so a key is created.
5. Move the time to **1:00** and turn the leaf open: **Rotation Y −90** (or **90** for the other way).
6. Stop recording.
7. Select the clip in the Project window and **untick Loop Time**.

### 3. Use the Door_Auto controller

Pressing *Create* also made a new Animator Controller. Replace it with a copy of the VRgarden one, which plays the clip forwards and backwards:

1. In `Assets/Animations`, select **Door_Auto.controller** and duplicate it (**Ctrl+D**). Rename it, e.g. `My Door_Auto`.
2. Double-click it to open the **Animator** window.
3. Select the state **Door**. In the Inspector, set **Motion** to your clip (`My Door Open`).
4. Leave everything else as it is: the state stays called **Door**, and **Speed › Multiplier** stays ticked with the parameter **Direction**.
5. Select the leaf (or `Hinge`). In its **Animator** component, set **Controller** to `My Door_Auto`.
6. Delete the controller that *Create* made in step 2.

### 4. Create the trigger zone

1. Right-click `My Door` › **Create Empty**, name it `Door Trigger Zone`.
2. **Add Component › Box Collider**, tick **Is Trigger** ✔.
3. Size the box (in the Box Collider):
   - **width**: the door's width plus a little (VRgarden: 1.37 m for a 1 m door);
   - **height**: about **2.2 m**, with its bottom on the floor;
   - **depth**: about **one door-width on each side** of the doorway (VRgarden: 2.54 m).

   The door then opens early enough, and only closes when the player is clear of the swinging leaf.
4. Set the zone's **Layer** to **Ignore Raycast**, so it doesn't catch the rays of the controllers.

### 5. Add the Auto Door component

1. On `Door Trigger Zone`: **Add Component › Auto Door**.
2. Drag the leaf (or `Hinge`), the object with the **Animator**, into **Door Animator**.

The component adds a kinematic Rigidbody by itself in Play mode, so triggers always work. Select the zone to see it in the Scene view: **yellow** = closed, **green** = open.

### 6. Check the player

The XR Origin must be tagged **`Player`** and have a **Character Controller**. This is already the case in VRgarden.

## Option C – Sliding door

A sliding door uses **exactly the same system**: the trigger zone, *Auto Door* and a copy of *Door_Auto*. Only the animation changes: the leaf **moves sideways** instead of turning. Follow Option B with these differences.

```
My Sliding Door           ← root: place and rotate the door with this
├── Leaf                  ← moves sideways: Animator (copy of Door_Auto) + Box Collider
├── Frame                 ← doesn't move (Static)
└── Door Trigger Zone     ← Box Collider (Is Trigger) + Auto Door
```

### 1. The model
- The pivot **doesn't matter**: the leaf slides, it doesn't turn. No `Hinge` object is needed.
- The leaf must be a **child** of the root, like in the tree above. The animation records the leaf's position **relative to its parent**, so you can move the whole door anywhere later.
- Leave room **in the wall** (or next to it) for the open leaf. Make sure the open leaf doesn't stick out of the other side of the wall.

### 2. Animate the sliding
1. Select `Leaf`, open **Window › Animation › Animation**, press **Create**, save e.g. `My Sliding Door Open.anim`.
2. Press **Record**.
3. At **0:00**, set the leaf's **Position X** to its closed value (e.g. 0) so a key is created.
4. At **1:00**, slide it open by **the width of the leaf**: e.g. **Position X 1** for a 1 m leaf. Use the axis that runs **along the wall**: X in most models, check with the move tool (**W**).
5. Stop recording and **untick Loop Time** on the clip.

Here you record the **position only** (no rotation).

**Feels more real:** in the Animation window, open **Curves** and make the key at 1:00 **Flat** (right-click the key › *Flat*): the door slows down before it stops.

### 3. Controller, trigger zone and Auto Door
Same as Option B, steps 3–6: a copy of **Door_Auto** with your clip in the **Door** state, on the leaf's **Animator**; then the trigger zone with **Auto Door**, its **Door Animator** pointing to `Leaf`.

A sliding leaf doesn't swing towards the player, so the zone can be **shallower**: about **1–1.5 m on each side** of the doorway is enough.

### Double sliding door (two leaves)
For two leaves that open in opposite directions, use **one** animation for both:
1. Put both leaves inside an empty object `Leaves` (child of the root).
2. Select `Leaves` and **Create** the clip on it, not on a leaf.
3. While recording, move the **left leaf** to −X and the **right leaf** to +X (each by its own width). The clip stores both.
4. Put the Door_Auto copy on the **Animator of `Leaves`**, and drag `Leaves` into **Door Animator**.

## Settings (Auto Door)

| Setting | What it does | Default |
|---|---|---|
| **Door Animator** | The Animator on the door leaf (or its hinge) | – |
| **Player Tag** | Tag of the object that opens the door | `Player` |
| **State Name** | Name of the state in the controller that holds the opening clip | `Door` |
| **Direction Parameter** | Float parameter that drives the state's speed (+1 opens, −1 closes) | `Direction` |
| **Speed** | Speed of the animation: 2 = twice as fast, 0.5 = half as fast | 1 |
| **Close Delay** | Wait after the player has left the zone before closing (s) | 0.25 |

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| The door doesn't open | XR Origin not tagged `Player`; *Is Trigger* off; *Door Animator* empty | Check steps 4–6 |
| The door opens or swings as soon as Play starts | The Animator uses the controller made by *Create*, not Door_Auto | Step 3 |
| The door opens and closes again and again | *Loop Time* is ticked on the clip | Untick it (step 2.7) |
| The door turns around its middle | The pivot is not on the hinge | Use a `Hinge` object (step 1.3) |
| The door opens towards the player | The rotation goes the wrong way | Change −90 to 90 in the clip (or the opposite) |
| A swinging door jumps to another place | The clip has Position keys | Delete the Position keys; keep only the rotation |
| A sliding door jumps to another place | The Animator is on the root, not on the leaf | Put the Animator (and the clip) on the leaf, a child of the root |
| A sliding door slides the wrong way, or up | Wrong axis or sign in the clip | Use the axis along the wall; change 1 to −1 |
| The open sliding door sticks out of the wall | It slides further than the wall pocket | Make the slide shorter, or the wall thicker |
| Only one leaf of a double door moves | The clip was made on one leaf | Make the clip on `Leaves` (Double sliding door) |
| The door closes on the player | The zone is too short | Make the zone deeper (step 4.3) |
| The door opens too late | The zone is too short in front of the door | Make the zone deeper, or raise *Speed* |
| I can walk through the closed door | The leaf has no collider | Add a Box Collider to the leaf |
| The door is dark | Moving objects get their light from light probes | Add a Light Probe Group (`* Lighting Check *` shows it) |
