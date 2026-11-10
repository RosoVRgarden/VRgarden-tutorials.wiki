Level of Detail (LOD) is a classic optimisation technique in 3D graphics. It is important because it adjusts the level of mesh detail based on distance. When an object is close, a higher level of detail is used, whereas at a distance, the mesh can be simplified, as it is not being closely observed. For a single object, you may use 3-4 different mesh levels, before ultimately culling it (making it disappear) when it becomes too far away.

In Unity 6, the process is fairly automatic, as it is now integrated into the import process. Additionally, I will demonstrate how to manually create LODs using the **Mantis LOD Editor** as you rather have more control on the process. Finally, **Impostors** are another type of LOD that greatly simplify meshes while still preserving their overall shape. They are best used for background elements.

## Unity 6 LOD

Unity’s new Mesh LOD system automatically creates and manages levels of detail for meshes on import, reducing polygon count and improving performance. Unlike traditional LOD tools, it doesn’t duplicate meshes; all LODs are stored in the original mesh’s index buffer. Best results on organic or high-density meshes like rocks, creatures, and sculptures.

**Generating LODs**

Runs at model import time, collapsing edges while preserving shape and avoiding visual artifacts. In the model’s Mesh LODs section, tick Generate Mesh LODs, tweak settings, and click Apply. Import time will increase slightly. Use the LOD slider in the Mesh Inspector to preview results. 

<p align="left"><img src="images/mesLOD1.jpg" width=70%></p>

**Project-wide control**

In the Project Settings, go to Quality > Level of Detail > Mesh LOD Threshold
higher values make Unity switch to lower-detail LODs sooner.

**Per-object control**

In the Mesh Renderer’s Mesh LOD section, adjust LOD Override or LOD Selection Bias.

<p align="left"><img src="images/mesLOD3.jpg" width=70%></p>

**Cross-Fading**

Smooths LOD swaps by blending the current and next LOD with dithering or transparency.
It works by enabling LOD Cross Fade in the URP Asset and turn on GPU Resident Drawer.

<p align="left"><img src="images/mesLOD4.jpg" width=70%></p>
<p align="left"><img src="images/mesLOD5.jpg" width=70%></p>

## Manual LOD

- **Progressive mesh**: one model that automatically shows fewer triangles when it is far from the camera. This is the method we recommend.
- **Simplified copy**: a lighter version of a model, made inside Unity, in a separate app or from the command line. This is useful for very heavy models, for example a scanned object or an archviz model with millions of triangles.

Mantis works with static models (furniture, rocks, buildings) and with skinned models (animated characters). It keeps UV seams, material borders and blend shapes (facial expressions), so textures and animations still look right after simplification.

[Asset Store page](https://assetstore.unity.com/packages/tools/modeling/mantis-lod-editor-professional-edition-37086) · [Official guide](https://www.mesh-online.net/guide.html) · [FAQ](https://www.mesh-online.net/faq.html) · [Video tutorial](https://youtu.be/j7DWZE-Hqag)

## Before you start: enable Read/Write

A progressive mesh needs to read the model's data while the game runs.
1. In the **Project** window, select the model file (FBX).
2. In the **Inspector**, open the **Model** tab.
3. Tick **Read/Write** (it may be called **Read/Write Enabled**) and click **Apply**.

If you forget, Mantis will remind you. Without it, the progressive mesh will not work on the headset.

## Method 1: Make a progressive mesh (recommended)

Use this for any object you place in your scene: furniture, props, trees, rocks, characters.

### Step 1: Generate the progressive mesh

1. Drag your model into the scene and select it in the **Hierarchy**.
2. Go to **Window > Mantis LOD Editor > Component > Editor > Mantis LOD Editor Professional**. This adds the Mantis component to the object.
3. In the Inspector, look at the Mantis component. You can preview the result in real time and check the triangle count as you change the quality.
4. Click **Save Progressive Mesh**. Mantis saves the result as a new asset in your project.

### Step 2: Replace the editor component with the runtime component

1. Remove the **Mantis LOD Editor Professional** component from the object (click the three dots on the component, then **Remove Component**).
2. With the object still selected, go to **Window > Mantis LOD Editor > Component > Runtime > Progressive Mesh Runtime**.
3. Drag the asset you saved in Step 1 onto the **Progressive Mesh** field of the **Progressive Mesh Runtime** component.

That's it. Press Play and move away from the object: it becomes lighter as it gets further from the camera.

### Useful runtime settings

- **Min LOD / Max LOD**: limit how far the simplification can go. If the object looks too poor when it is far away, lower **Max LOD** to keep more detail.
- **Cull By Size / Cull By Distance**: choose whether the detail changes according to the object's size on screen or its distance from the camera.
- **Optimize On The Fly**: if the view blinks when you test in VR in the editor (with the Mock HMD), turn this option off.

## Method 2: Make many progressive meshes at once (batch)

Use this when you have a whole folder of models, for example all the props from an asset pack.

1. Create a folder called **Resources** inside **Assets** (`Assets/Resources`).
2. Copy all the models you want to convert into that folder.
3. Go to **Window > Mantis LOD Editor > Assets > Create > Mantis LOD Editor Batch**.
4. Click **Batch Generate**. The progressive meshes are saved in the same folder.
5. For each object in your scene, add a **Progressive Mesh Runtime** component and drag its progressive mesh asset onto it, as in Method 1, Step 2.

## Tips for architecture models

- **Sharp edges**: buildings and furniture from CAD or Rhino have many sharp edges. Turn on **Protect Hard Edge** so corners stay crisp.
- **Long thin triangles**: turn on **Beautiful Triangles** to avoid long, narrow triangles that can cause shading problems.
- **Keep detail where it matters**: you can paint a vertex colour map (red channel) on the model to tell Mantis which areas must keep more detail, such as a character's face or a carved ornament. A free painter for Unity is available here: [SimpleVertexPainter](https://github.com/meshonline/SimpleVertexPainter).
- **Check before you delete**: keep the original model until you are happy with the result. You can always generate the progressive mesh again.
- **Big objects only**: there is little benefit in simplifying small, simple objects (a box, a plank). Focus on heavy models: trees, sculptures, scanned objects, detailed furniture and characters.

## AutoLOD - Mesh Decimator

AutoLOD creates lighter versions of your 3D models and sets them up as a Unity **LOD Group** in one click. Lighter models make your scene run faster, which matters a lot in VR, where the headset has to draw everything twice (once for each eye).

It works with normal models (furniture, rocks, buildings), with animated characters (Skinned Mesh Renderer and blend shapes), with models that use several materials, and with prefabs, without unpacking them. It works with Unity 6.3.

[Asset Store page](https://assetstore.unity.com/packages/tools/utilities/autolod-mesh-decimator-185662) · [Official documentation](https://leochaumartin.com/wiki/index.php/AutoLOD)

## Method 1: The AutoLOD window (one or several objects)

This is the method to use most of the time.

### Step 1: Open the window and add your objects

1. Go to **Window > AutoLOD > MeshDecimator**.
2. Drag the object(s) from your **Hierarchy** into the **Targets** area. You can drag several objects at once.

An object is only accepted if it has a **Mesh Renderer** or a **Skinned Mesh Renderer** (the component that draws the model). If an object is refused, select its child that holds the mesh instead.

### Step 2: Choose the settings

- **Common Settings** apply to every object in the list. Start here.
- To give one object different settings, fold out that object in the Targets list. Its settings panel looks the same as Common Settings.

The main settings are:

- **LOD levels**: how many versions to make (up to 8). Two or three is usually enough. Setting it to 1 only hides the object when it is far away.
- **Reduction rate**: how many triangles each version removes. If you tick **Auto** next to the slider, AutoLOD picks a sensible rate from the distance at which each LOD appears.
- **LOD transition heights**: when each version appears, measured as the size of the object on screen.
- **Backend**: choose **Fast** to test quickly, or **High Quality** for the final version. High Quality keeps textures better aligned and keeps the edges of the mesh in place (important for terrain pieces and modular walls that must fit together).
- **Save path**: the folder where the lighter meshes are saved. AutoLOD creates the folder if it does not exist.

### Step 3: Generate

1. Click **Generate LOD**.
2. AutoLOD adds a **LOD Group** to each object with all the versions.
3. Select the object and look at the **LOD Group** in the Inspector. Drag the camera icon along the LOD bar to preview each version.

If you don't like the result, use **Edit > Undo**, change the settings and generate again.

## Method 2: One LOD Group for a cluster of objects

Use this for a group of props that belong together, for example a pile of crates, a table with chairs, or a shelf with objects. The whole cluster switches at the same time.

1. Select the parent object that contains all the pieces.
2. Click **Add Component** and add a **LOD Group**.
3. Drag all the pieces (their renderers) into **LOD 0**.
4. Open the LOD Group's menu (the three dots on the component) and choose the AutoLOD option to generate the missing LOD levels.

The reduction for each level follows the transition height you set on that level. To redo one level only, delete its renderers and generate again: levels that already have renderers are not changed.

These meshes are saved in the default AutoLOD folder. You can change it in **Edit > Preferences > AutoLOD Settings**.

## Tips

- **Save before you start**: generating LODs for a very heavy model can freeze Unity for a while. A progress bar shows how far it has got.
- **Prefabs**: you can apply the changes to the prefab, as long as the meshes were saved in your Assets folder.
- **Focus on heavy models**: trees, sculptures, scanned objects, detailed furniture and characters. Simple objects such as a box or a plank do not need LODs.
- **Scripts**: if an object has custom scripts that use its mesh or renderer, check that they still work after AutoLOD.
- **Check in the headset**: look at the switch between levels in VR. If you can see the model "pop", move the transition further away or use a lower reduction rate.

## Comparaison

| | Mantis LOD Editor Pro | AutoLOD – Mesh Decimator |
|---|---|---|
| **Main method** | Progressive mesh: one asset that changes detail smoothly at runtime | Standard Unity LOD Group, with up to 8 lighter copies |
| **How you use it** | Add the Mantis component, Save Progressive Mesh, then swap it for the runtime component (several steps) | Drag objects from the Hierarchy into the window, click **Generate LOD** (one click) |
| **Groups of props** | One object at a time, or a whole folder in batch (Resources folder) | One LOD Group for a whole cluster (e.g. a table with chairs) |
| **Prefabs** | Works on scene objects | Works directly on prefabs, without unpacking |
| **Very heavy models** | Standalone app and command line, outside Unity (scans, CAD) | Inside Unity only; Unity can freeze on huge meshes |
| **Quality control** | Protect hard edges, beautiful triangles, painted detail map | Fast or High Quality backend, reduction rate per LOD level |
| **Memory** | Progressive mesh needs Read/Write enabled (uses more memory) | Normal Unity LODs, nothing extra |
| **Characters** | Skinned meshes and blend shapes | Skinned meshes and blend shapes |
| **Unity versions** | 2019.4 and newer (works with Unity 6) | 2020.3 up to Unity 6.3 |
| **Learning curve** | Medium | Low |
| **User rating** | 5/5 (58 ratings) | 5/5 (51 ratings) |
| **Users praise** | Best quality on complex meshes, keeps blend shapes, standalone and command-line tools | One-click simplicity, works on prefabs, very responsive developer |
| **Users warn** | Learning curve, confusing docs, keep a backup of the original model | Preview can be confusing; drag objects from the Hierarchy, not the Project window |
| **Best for** | Very heavy models, sharp architectural edges, areas that must keep detail | Everyday LODs for students, asset-pack props, quick results |
