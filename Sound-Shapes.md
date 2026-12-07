# Sound Shapes : Dynamic Audio Areas

Sound Shapes makes a sound follow the player inside an **area** (a lake, a road, a forest edge…) instead of playing from one fixed point. Here is the [manual](https://telepresentgames.dk/Unity%20Asset/SoundShapes/1.5%20Documentation/index.html#docs%2Fzones%2FAreaModes.html).

## 1. Access it

1. Select a GameObject and click **Add Component → Sound Shapes → Audio Zone** (or search for "Audio Zone").
2. Open the demo scene in the **Sound Shapes** folder and press Play.

## 2. Area modes

Choose the mode in the toolbar at the top of the Audio Zone component.

| Mode | The sound… | Use it for |
|---|---|---|
| **Shape Mode** | moves inside an area or along a line you draw. **Closed Shape** on = filled area, off = path. | Lakes, fields, rivers, roads |
| **Mesh Mode** | slides over the surface of one or more meshes (**Mesh Filters** list). | Complex objects like a waterfall or a building. Heaviest mode; use simple meshes. |
| **Multi-Emitter Mode** | plays from several points, each only while the player is near. | Repeated sources: campfires, vents, birds |

**Drawing points** (Shape and Multi-Emitter): click **Enter Draw Mode**, then click on the ground in the Scene view.
- Hold and drag for **Freehand**.
- Click on a line to insert a point.
- **Delete** removes the selected point, **Esc** stops drawing, **Ctrl+Z** undoes.

## 3. Organise it

Put the **Audio Zone** on the object that defines the area, and the **Audio Source** on a **child** object:

![Hierarchy: Lake Water holds the Audio Zone; its child Audio Source plays the sound](images/SoundShapes_Hierarchy.jpg)

- **Lake Water**: has the **Audio Zone** component (Shape Mode, drawn around the lake).
- **Audio Source** (child): has the **AudioSource** with the water clip. Assign it to the zone's **Audio Source** field.

**Why a child?** The zone moves the Audio Source every frame. If both were on the same object, the whole zone would move with the sound.

## 4. Set up a 3D Audio Source

On the child's **AudioSource**:

| Setting | Value | Why |
|---|---|---|
| AudioClip | your ambient sound | — |
| **Play On Awake** | ✔ | Sound Shapes does not start playback |
| **Loop** | ✔ | continuous ambience |
| **Spatial Blend** | **1 (3D)** | positional sound that fades with distance |
| **Doppler Level** | **0** | avoids pitch wobble as the source moves |
| Volume Rolloff | Logarithmic (or Custom) | natural fall-off |
| Min / Max Distance | e.g. 2 / 30 | full volume within Min, silent beyond Max |

**Max Distance** also sets when the zone starts following the player (the red outline around the zone), as long as **Trigger Distance** is 0.

**Test:** click **Start Preview** on the Audio Zone to hear it in the editor without pressing Play.
