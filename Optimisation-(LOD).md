Level of Detail (LOD) is a classic optimisation technique in 3D graphics. It is important because it adjusts the level of mesh detail based on distance. When an object is close, a higher level of detail is used, whereas at a distance, the mesh can be simplified, as it is not being closely observed. For a single object, you may use 3-4 different mesh levels, before ultimately culling it (making it disappear) when it becomes too far away.

In Unity 6, the process is fairly automatic, as it is now integrated into the import process. Additionally, I will demonstrate how to manually create LODs using the Mantis LOD Editor as you rather have more control on the process. Finally, Impostors are another type of LOD that greatly simplify meshes while still preserving their overall shape. They are best used for background elements.

Unity 6 LOD

Manual LOD

Impostors
