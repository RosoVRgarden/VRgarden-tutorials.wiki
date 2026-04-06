Level of Detail (LOD) is a classic optimisation technique in 3D graphics. It is important because it adjusts the level of mesh detail based on distance. When an object is close, a higher level of detail is used, whereas at a distance, the mesh can be simplified, as it is not being closely observed. For a single object, you may use 3-4 different mesh levels, before ultimately culling it (making it disappear) when it becomes too far away.

In Unity 6, the process is fairly automatic, as it is now integrated into the import process. Additionally, I will demonstrate how to manually create LODs using the Mantis LOD Editor as you rather have more control on the process. Finally, Impostors are another type of LOD that greatly simplify meshes while still preserving their overall shape. They are best used for background elements.

## Unity 6 LOD

Unity’s new Mesh LOD system automatically creates and manages levels of detail for meshes on import, reducing polygon count and improving performance. Unlike traditional LOD tools, it doesn’t create extra GameObjects or duplicate meshes; all LODs are stored in the original mesh’s index buffer, reusing the same vertex buffer.

How It Works

Runs at model import time, collapsing edges while preserving shape and avoiding visual artifacts.
Needs at least 256 triangles to start simplification, and stops if too few remain (~64), if it hits the Limit LODs setting, or if no more vertices can be removed.
Each LOD has roughly half the indices of the previous one.
Best results on organic or high-density meshes like rocks, creatures, and sculptures.
Maximum memory increase is ~100% of the index buffer, far smaller than LOD Groups which duplicate full vertex data.
Generating LODs

In the model’s Mesh LODs section, tick Generate Mesh LODs, tweak settings, and click Apply.
Import time will increase slightly.
Use the LOD slider in the Mesh Inspector to preview results.
Not recommended for meshes already using _LODx naming unless required
To remove LOD data, untick the box and re-apply.
Runtime LOD Selection

Unity picks the LOD based on the object’s screen size.
Project-wide control: Quality > Level of Detail > Mesh LOD Threshold — higher values make Unity switch to lower-detail LODs sooner.
Per-object control: In the Mesh Renderer’s Mesh LOD section, adjust LOD Override or LOD Selection Bias.
Test with different assets and camera movement to balance quality, performance, and smoothness.
Cross-Fading

Smooths LOD swaps by blending the current and next LOD with dithering or transparency.
In URP: enable LOD Cross Fade in the URP Asset and turn on GPU Resident Drawer.
In Built-in RP: enable LOD Cross Fade in Project Settings > Quality > Level of Detail.

Manual LOD

Impostors
