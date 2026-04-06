Level of Detail (LOD) is a classic optimisation technique in 3D graphics. It is important because it adjusts the level of mesh detail based on distance. When an object is close, a higher level of detail is used, whereas at a distance, the mesh can be simplified, as it is not being closely observed. For a single object, you may use 3-4 different mesh levels, before ultimately culling it (making it disappear) when it becomes too far away.

In Unity 6, the process is fairly automatic, as it is now integrated into the import process. Additionally, I will demonstrate how to manually create LODs using the Mantis LOD Editor as you rather have more control on the process. Finally, Impostors are another type of LOD that greatly simplify meshes while still preserving their overall shape. They are best used for background elements.

## Unity 6 LOD

Unity’s new Mesh LOD system automatically creates and manages levels of detail for meshes on import, reducing polygon count and improving performance. Unlike traditional LOD tools, it doesn’t duplicate meshes; all LODs are stored in the original mesh’s index buffer. Best results on organic or high-density meshes like rocks, creatures, and sculptures.

**Generating LODs**

Runs at model import time, collapsing edges while preserving shape and avoiding visual artifacts. In the model’s Mesh LODs section, tick Generate Mesh LODs, tweak settings, and click Apply. Import time will increase slightly. Use the LOD slider in the Mesh Inspector to preview results. 

<p align="left"><img src="images/MeshLOD1.jpg" width=50%></p>

**Project-wide control**

In the Project Settings, go to Quality > Level of Detail > Mesh LOD Threshold
higher values make Unity switch to lower-detail LODs sooner.

**Per-object control**

In the Mesh Renderer’s Mesh LOD section, adjust LOD Override or LOD Selection Bias.

<p align="left"><img src="images/MeshLOD3.jpg" width=50%></p>

**Cross-Fading**

Smooths LOD swaps by blending the current and next LOD with dithering or transparency.
It works by enabling LOD Cross Fade in the URP Asset and turn on GPU Resident Drawer.

<p align="left"><img src="images/MeshLOD4.jpg" width=50%></p>
<p align="left"><img src="images/MeshLOD5.jpg" width=50%></p>

## Manual LOD

## Impostors
