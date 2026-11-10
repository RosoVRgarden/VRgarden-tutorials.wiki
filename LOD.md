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

# VRgarden: Mantis LOD Editor

Mantis LOD Editor (Professional Edition) reduces the number of triangles in your 3D models. Lighter models make your scene run faster, which matters a lot in VR, where the headset has to draw everything twice (once for each eye).

The tool does this in two ways:

- **Progressive mesh**: one model that automatically shows fewer triangles when it is far from the camera. This is the method we recommend.
- **Simplified copy**: a lighter version of a model, made inside Unity, in a separate app or from the command line. This is useful for very heavy models, for example a scanned object or an archviz model with millions of triangles.

Mantis works with static models (furniture, rocks, buildings) and with skinned models (animated characters). It keeps UV seams, material borders and blend shapes (facial expressions), so textures and animations still look right after simplification.

[Asset Store page](https://assetstore.unity.com/packages/tools/modeling/mantis-lod-editor-professional-edition-37086) · [Official guide](https://www.mesh-online.net/guide.html) · [FAQ](https://www.mesh-online.net/faq.html) · [Video tutorial](https://youtu.be/j7DWZE-Hqag)

## What is LOD?

LOD means **Level of Detail**. An object close to you needs all its details. The same object 50 metres away only covers a few pixels on the screen, so most of its triangles are wasted. With LOD, Unity shows a lighter version of the model when it is far away.

Normally you would have to make several versions of each model by hand (LOD0, LOD1, LOD2...). Mantis does it for you.

## Installation

1. Import the package from the Package Manager (**Window > Package Manager > My Assets**).
2. Check that the **MantisLODEditor** folder is in your **Assets** folder.
3. If you want the standalone app or the command-line tool, unzip `MantisLODEditor/Utility/Standalone.zip` and `MantisLODEditor/Utility/CommandLine.zip`.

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

## Method 3: Simplify a very heavy model outside Unity

Some models are too heavy to open comfortably in Unity (scans, archviz models, CAD exports). Simplify them first, then import the lighter version.

### With the standalone app

1. Open the folder where you unzipped **Standalone.zip**.
2. On Windows, open the **Win32** folder and double-click **MantisLODEditor.exe**. On Mac, open the **Mac** folder and double-click **MantisLODEditor.app**. If your Mac blocks it, right-click the app, choose **Open**, then click **Open** again.
3. Open your model (FBX is recommended; DAE, OBJ, DXF and 3DS also work).
4. Drag the quality slider or type a number until the model looks right with fewer triangles.
5. To give different parts different quality, select those parts first, then change the quality. If nothing is selected, the change applies to the whole model.
6. Save the result as FBX and import it into Unity.

### With the command line

The command-line tool `mle` can simplify one file or a whole folder. Some examples (on Windows, use `mle.exe` instead of `./mle`):

```
./mle -t 3000 -i chair.fbx -o chair_3000.fbx      # at most 3,000 triangles
./mle -t 25% -i chair.fbx -o chair_25.fbx         # keep 25% of the triangles
./mle -b y -d y -s y -t 8000 -i scan.fbx -o scan_light.fbx
```

- `-b y` protects open edges (borders of the mesh)
- `-d y` protects small details
- `-s y` keeps the model symmetrical
- `-t` sets the maximum number of triangles, or a percentage

Run `./mle` with no options to see all the settings.

## Tips for architecture models

- **Sharp edges**: buildings and furniture from CAD or Rhino have many sharp edges. Turn on **Protect Hard Edge** so corners stay crisp.
- **Long thin triangles**: turn on **Beautiful Triangles** to avoid long, narrow triangles that can cause shading problems.
- **Keep detail where it matters**: you can paint a vertex colour map (red channel) on the model to tell Mantis which areas must keep more detail, such as a character's face or a carved ornament. A free painter for Unity is available here: [SimpleVertexPainter](https://github.com/meshonline/SimpleVertexPainter).
- **Check before you delete**: keep the original model until you are happy with the result. You can always generate the progressive mesh again.
- **Big objects only**: there is little benefit in simplifying small, simple objects (a box, a plank). Focus on heavy models: trees, sculptures, scanned objects, detailed furniture and characters.

## Quick summary

| I want to... | Use |
|---|---|
| Make one object lighter when it is far away | Method 1: progressive mesh |
| Convert a whole folder of models | Method 2: batch |
| Simplify a huge scan or CAD model | Method 3: standalone app or command line |


## Impostors
