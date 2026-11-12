# Rowing boat: set up a boat on your own water

VRgarden has a **rowing locomotion**: the player sits in a boat and moves by **rowing with both controllers**. You can use it on any water, with the VRgarden boat or with **your own boat model**. No code is needed: only components, three **tags** and a few objects.

## How it works

1. **Get in:** the player walks into the boat. They sit down low, facing the front (bow). Walking, turning, jumping, gravity and swimming switch off.
2. **Take the oars:** the player holds **both grips**. The boat pushes away from the shore by itself, so the oars don't touch it.
3. **Row:** **pull the controllers towards you** (power stroke), then bring them forward again (recovery). The boat waits for the **full movement** before it decides: only the power stroke moves it, so it never goes forward and then back. The power stroke is the half done with the **grip held**; if you hold the grips all the time, it is the **faster** half. The very first stroke moves the boat once you bring your hands back. A longer stroke with **one hand turns** the boat (left hand → turns right, like real oars). To row **backwards**, push fast and bring the hands back slowly (or hold the grips only while pushing).
4. **Get out:** press **A or X** (Quest) or a **trackpad** (Vive), with either hand. The boat goes back to the nearest shore by itself, then the player steps out onto it.

## The three tags

| Tag | Put it on | Why |
|---|---|---|
| **`water`** | The invisible water volume (Box Collider, *Is Trigger*) | Where the boat can float. See the [Swimming setup](Swimming-Setup) page. |
| **`boat`** | The boat's root object | So the player can get in |
| **`surface`** | The ground where the player gets out (floor, jetty, shore) – with a collider | Where the boat docks and the player steps out |

If a tag is not in the list: **Tag › Add Tag… › +**, type it in lower case, save, then select it.

## Option A – Use the VRgarden boat

1. Make sure your water is ready and tagged **`water`** ([Swimming setup](Swimming-Setup)).
2. Select **Rowing Boat** in the Hierarchy and duplicate it (**Ctrl+D** / **Cmd+D**).
3. Move it onto your water, **next to the shore**, with a small gap (about 10 cm).
4. Tag the shore **`surface`**.
5. Press **Play** and test in the headset.

## Option B – Use your own boat model

### 1. Place the model
1. Drag your boat model (FBX) into the scene. Name the root object, e.g. `My Boat`.
2. Put it on the water: the bottom of the hull slightly **below** the water surface.
3. Turn it so the **bow points along the blue Z arrow** of the root (the direction it will move).
4. Leave it **not Static**: the boat moves. It gets its light from the **Light Probes**.

### 2. Add the component and the tag
1. On the root: **Add Component › Rowing Boat**.
2. Set the root's **Tag** to **`boat`**.

### 3. Create the seat
1. Right-click the boat › **Create Empty**, name it `Seat`.
2. Place it **on the seat**, where the player sits. Its **blue arrow (Z)** must point to the **bow**.
3. Drag it into **Rowing Boat › Seat**.

### 4. Create the boarding zone
1. Right-click the boat › **Create Empty**, name it `Boarding Zone`.
2. **Add Component › Box Collider**, tick **Is Trigger** ✔.
3. Make the box cover the whole boat, about **2.2 m high**, and about **40 cm wider** than the boat on each side (so a player standing at the shore edge is inside it).
4. Drag it into **Rowing Boat › Boarding Zone**.

### 5. Set the hull size
In **Rowing Boat › Hull Half Size**, enter **half the width (X)** and **half the length (Y)** of the boat in metres. Select the boat: the **cyan rectangle** in the Scene view should match the hull. The boat uses it to stay on the water and stop at the shore.

### 6. Oars (optional)
Without oars the boat still works. To have oars that follow the hands:
1. For each oar, create an empty object at the **oarlock** (where the oar turns), e.g. `Left Oar`, `Right Oar`.
2. Put the oar model inside it so that the **handle points along the blue Z arrow** (towards the inside of the boat) and the blade points outwards.
3. Remove any **collider** from the oar models.
4. Drag the two empty objects into **Rowing Boat › Left Oar / Right Oar**.
5. Rotate them into a resting position (along the hull): they go back to it when the player isn't rowing.

### 7. Check the XR Origin
The rowing script is already in VRgarden: **XR Origin › Locomotion › Row** (*Boat Rowing Provider*). For a new XR Origin: create an empty object under **Locomotion**, name it `Row`, and **Add Component › Boat Rowing Provider**. The hands are found automatically.

## Settings

### Rowing Boat (on the boat)

| Setting | What it does | Default |
|---|---|---|
| **Seat / Boarding Zone / Left Oar / Right Oar** | The parts made above | – |
| **Water Tag** | Tag of the water the boat floats on | `water` |
| **Hull Half Size** | Half width (X) and half length (Y), in metres | 0.6 × 1.25 |
| **Stroke Power** | Speed gained per metre of power stroke (m/s) | 1.5 |
| **Turn Power** | How strongly a longer stroke with one hand turns the boat | 40 |
| **Min Stroke Length** | Shorter hand movements and small wobbles are ignored (m) | 0.1 |
| **Max Speed / Max Turn Speed** | Top speed (m/s) / turning (°/s) | 2.5 / 60 |
| **Drag / Turn Drag** | Higher = the boat glides less | 0.6 / 2 |

### Boat Rowing Provider (XR Origin › Locomotion › Row)

| Setting | What it does | Default |
|---|---|---|
| **Boat Tag / Surface Tag** | Tags of boats and shores | `boat` / `surface` |
| **Exit Input** | Button to get out | A or X (Quest), either trackpad (Vive) |
| **Seated Eye Height** | Eye height above the seat | 0.85 m |
| **Oar Clearance** | Open water kept from the shore after taking the oars | 1.5 m |
| **Auto Speed** | Speed when pushing off and going back | 0.8 m/s |
| **Ease In Time / Ease Out Distance** | Smooth start and stop of these moves | 0.5 s / 0.4 m |
| **Step In Distance** | How far onto the shore the player is placed | 0.6 m |
| **Max Shore Search** | How far the boat looks for a shore | 50 m |

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Nothing happens when I walk into the boat | Root not tagged `boat`, or the Boarding Zone is not a trigger / too small | Check steps 2 and 4 |
| I sit facing backwards | The Seat's blue arrow points to the stern | Rotate the Seat 180° |
| The boat doesn't move | The hull overlaps the shore, or Hull Half Size is too big | Move the boat a little onto the water; check the cyan rectangle |
| Rowing is too slow / too fast | Strength of the strokes | Change **Stroke Power** (and **Drag**) |
| Short strokes don't move the boat | Movements under **Min Stroke Length** are ignored | Make longer strokes, or lower Min Stroke Length (e.g. 0.06) |
| The boat goes backwards when I row | The return movement is faster than the pull | Pull faster than you bring the hands back, or release the grips on the way back |
| Pressing A or X does nothing | No shore tagged `surface` nearby, or the shore has no collider | Tag the shore and give it a (non-trigger) collider |
| I step out into the water | The shore's collider doesn't match its shape | Use a **Box Collider** on the shore |
| The oars point the wrong way | The oar pivot's Z arrow doesn't point at the handle | Rotate the oar model inside its pivot |
| The boat is very dark | It's not static, so it needs light probes | Add a Light Probe Group (**Tools › VRgarden › Lighting Check**) |
| The boat passes through a post | Only the 4 hull corners are checked | Make thin obstacles part of the shore, or keep them out of the water |
