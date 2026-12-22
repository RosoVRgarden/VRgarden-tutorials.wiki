Level of Detail (LOD) is a classic optimisation technique in 3D graphics. It is important because it adjusts the level of mesh detail based on distance. When an object is close, a higher level of detail is used, whereas at a distance, the mesh can be simplified, as it is not being closely observed. For a single object, you may use 3-4 different mesh levels, before ultimately culling it (making it disappear) when it becomes too far away.

In Unity 6, the process is fairly automatic, as it is now integrated into the import process. However, not all LOD are made equal, [check this video to learn about the various technique, including Unreal Nanite](https://www.youtube.com/watch?v=cWngvrHRj0o).

## Unity 6 LOD

Unity’s new Mesh LOD system automatically creates and manages levels of detail for meshes on import, reducing polygon count and improving performance. Unlike traditional LOD tools, it doesn’t duplicate meshes; all LODs are stored in the original mesh’s index buffer. Best results on organic or high-density meshes like rocks, creatures, and sculptures.

## Step 1: Generate the Mesh LODs

1. In the **Project** window, select your model file (FBX).
2. In the **Inspector**, open the **Model** tab.
3. Halfway down, find the **Mesh LOD** section and tick **Generate Mesh LODs**.
4. Click **Apply**.

To check the result, drag the model into the scene, select it and look at the **Mesh Filter** component in the Inspector. The preview at the top shows each level with its triangle count. For example, a car of about 13,000 triangles gives roughly 13,000, then 4,000, then 2,000...

To remove the LODs, untick **Generate Mesh LODs** and click **Apply** again.

<p align="left"><img src="images/mesLOD1.jpg" width=70%></p>

### How it works

- Unity removes edges while trying to keep the shape of the model.
- Each level has roughly **half** the triangles of the one before.
- The model needs **at least 256 triangles**. Unity stops simplifying when a level gets down to about **64 triangles**.
- It works best on **organic or very detailed models**: rocks, trees, sculptures, creatures, scanned objects. Simple architectural shapes (a box, a wall) gain little.

You can see it working: switch the Scene view to **Wireframe** and move the camera away from the object. The triangles disappear as you get further away.

## Step 2: Choose when the levels change (whole project)

1. Go to **Edit > Project Settings > Quality**.
2. Find the **Level of Detail** section.
3. Change the **Mesh LOD Threshold**.

A higher value makes the lighter levels appear sooner (closer to the camera). This is faster, but the models can start to look damaged. A lower value keeps the detailed version for longer. Find the value that looks right in your headset.

## Step 3: Adjust one object only

Sometimes one object needs different settings from the rest of the project, for example an important sculpture that should keep its details.

1. Select the object in the **Hierarchy**.
2. In the **Mesh Renderer** component, find the **Mesh LOD** settings.
3. Change the **Selection Bias**:
   - Left: keep the detailed version for longer
   - Right: switch to the lighter versions sooner.
4. You can also **override** the level and force the object to always use one specific LOD.

<p align="left"><img src="images/mesLOD3.jpg" width=70%></p>

## Step 4: Make the transitions smoother (cross-fade)

By default, you may see the model "pop" when it changes level. To fade smoothly from one level to the next, turn on the **GPU Resident Drawer**:

1. Go to **Edit > Project Settings > Graphics** and click your render pipeline asset (the URP asset).
2. In the asset, set **GPU Resident Drawer** to **Instanced Drawing**.
3. Unity will ask you to set **BatchRendererGroup Variants** to **Keep All**. Go back to **Project Settings > Graphics** and change it.
4. In the URP asset, make sure **LOD Cross Fade** is ticked.

<p align="left"><img src="images/mesLOD5.jpg" width=70%></p>
<p align="left"><img src="images/mesLOD4.jpg" width=70%></p>

