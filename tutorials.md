# Making a river with KWS using MicroVerse and Genesis

Draw one spline and use it twice: **MicroVerse** carves the riverbed into the terrain, and **KWS Water System** fills it with flowing water. The two are kept in sync by Genesis's **Sync Kws Spline** component.

**What you need**
- A terrain set up with **MicroVerse**
- **Genesis for MicroVerse**, for the Sync Kws Spline component
- **KWS Water System**
- Unity's **Splines** package

---

## 1. Draw the river path

In the **Hierarchy**, select your MicroVerse object, right-click and choose **Spline › Draw Splines Tool…**.

![Spline menu](images/GenesisRiver_01.jpg)

Click on the terrain to place the points (knots) along the river's course, from source to mouth. The new **Spline** object lists its knots in the Inspector. Leave **Closed** unticked, because a river is an open path.

![Spline knots](images/GenesisRiver_02.jpg)

> **Tip:** a few well-spaced knots give a smoother river than many close ones. You can move the knots later with the Spline Edit Mode in the Scene Tools overlay.

## 2. Make MicroVerse carve the riverbed

On the Spline object, click **Add Component** and add **Spline Path** (MicroVerse).

<img src="images/GenesisRiver_03.jpg" width="400">

## 3. Add the KWS synchronisation

Click **Add Component** again and add **Sync Kws Spline** (KWS River Synchronization, experimental). It will link the spline to the KWS water.

![Sync Kws Spline added](images/GenesisRiver_04.jpg)

For now, the **Spline Path** field is filled in and **River Spline** is empty.

## 4. Create the KWS water

In the Hierarchy, right-click and choose **Effects › Water System**.

![Create Water System](images/GenesisRiver_05.jpg)

On the new **Water System**:

1. Under **Mesh**, set **Render Mode** to **River**.
2. Adjust the look:
   - **Color Settings**: transparency, water colour, turbidity and turbidity colour, to make the water clear or murky.
   - **Waves**: wind speed and turbulence.
3. Leave **Volumetric Lighting**, **Caustic** and **Underwater** on if you want the water to look good from below too.

![Water System settings](images/GenesisRiver_06.jpg)

## 5. Link the water to the spline

Go back to the Spline object. In **Sync Kws Spline**, drag the **Water System** into **River Spline**, then click **Update**.

![Link and update](images/GenesisRiver_07.jpg)

The KWS river now follows your spline.

## 6. Shape the riverbed

In **Spline Path**, tick **Modify Height Map** and set:

| Setting | What it does | Example |
|---|---|---|
| **Width** | Width of the carved channel | 1 at first, then about 8 |
| **Smoothness** | How soft the banks are | 2 |
| **Trench** | How deep the channel is cut | 2.5 |
| **Embankment Easing** | The shape of the banks | Linear |

![First settings](images/GenesisRiver_08.jpg)

At first the water is wider than the narrow channel, so it lies flat over the terrain:

![Water too wide for the channel](images/GenesisRiver_09.jpg)

Widen the channel until it holds the water. In the example, **Width** goes from 1 to **7.86**.

![Wider channel](images/GenesisRiver_10.jpg)

## 7. Lower the water into the bed

In **Sync Kws Spline**, set **Offset Y** to a negative value so the water surface sits inside the trench instead of at ground level. The example uses **-1.93**, a little less than the 2.5 trench depth. Click **Update** again.

![Offset Y](images/GenesisRiver_11.jpg)

---

## Sync Kws Spline settings

| Setting | Use |
|---|---|
| **Sync Enabled** | Keeps the water following the spline when you edit it |
| **Offset Y** | Raises or lowers the water surface; negative values put it inside the riverbed |
| **Use Width / Additional Width** | Take the river width from the spline, plus extra width |
| **Sampling / Interpolation Resolution** | How closely the water follows the curve |
| **Reduction Epsilon** | Simplifies the path; higher values give fewer points |
| **Adjust Flow Heights / Adjust Flow Widths** | Fit the water's height and width to the carved bed |

## Troubleshooting

| Problem | Fix |
|---|---|
| Water floats over the terrain | Make **Offset Y** more negative, or increase **Trench** |
| Water spills over the banks | Increase **Width** in Spline Path, or reduce the water width |
| The water doesn't follow the spline | Check that **River Spline** is assigned, then click **Update** |
| Banks are too sharp | Raise **Smoothness** |

## Finishing touches

- Add the **R.A.M 3** or **MicroSplat** wetness and stream layers along the banks.
- Scatter rocks and riverbank plants with MicroVerse.
- Add the **MicroVerse Ambiance** module for running-water sound along the river.
