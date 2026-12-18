# Unity Mesh LOD, Nanite and Magic LOD

**Source:** "Unity Mesh LOD, Nanite - And the Truth About Paid LOD Assets", New Game Studio<br>
https://www.youtube.com/watch?v=cWngvrHRj0o<br>
https://assetstore.unity.com/packages/tools/utilities/magic-lod-burst-mesh-optimizer-402168<br>
**Note:** the video is made by the developer of *Magic LOD*, a paid Asset Store tool, and ends by promoting it. Read the comparisons with that in mind.

---

## 1. What LODs are

LOD means level of detail. Close up, the full model is drawn. As it gets further away and covers less of the screen, drawing every triangle wastes GPU time on detail nobody can see, so a simplified version is swapped in. These versions can be made by hand by an artist or generated automatically, and the video is about automatic generation.

## 2. How Unity actually stores geometry

The GPU receives a vertex buffer and an index buffer. "Index buffer" is more accurate than "triangle buffer", because indices can also describe quads, lines or points, though triangles are by far the most common. A vertex is not just a position: it is a bundle of attributes (position, normal, tangent, colour and several UV channels). The key rule is that **one vertex can hold only one value for each attribute**: one position, one normal, one colour.

## 3. Why a cube has 24 vertices: seams

At each corner of a cube, three flat faces meet, each needing its own normal. Since a vertex can store only one normal, Unity creates three vertices at the same position, so 8 corners × 3 = 24 vertices. Wherever a point needs more than one value for an attribute, it gets duplicated, and the result is called a seam:
- **Normal seams:** hard edges.
- **UV seams:** where a vertex sits on the border between two texture islands and needs two sets of texture coordinates.

## 4. Why seams are the main headache for LOD generators

If a simplifier collapses an edge but moves only one of the duplicated vertices at a seam, the copies separate and the mesh tears open. Handling seams properly is the hardest part of automatic LOD generation.

## 5. Unity Mesh LOD: built to save memory

Traditional LOD groups store a separate model (its own vertex and index buffers) for each level. Unity's Mesh LOD keeps **one vertex buffer** and only swaps in **smaller index buffers** with fewer triangles as distance increases. Memory savings are large. The trade-offs:
- **Skinned meshes:** the skinned mesh renderer still deforms every vertex, even when only a few are drawn.
- **Fixed vertices:** because the vertex buffer can't change, the algorithm can't move vertices to smooth collapsed edges or protect the silhouette. Tearing is therefore a limitation of the design rather than a bug.

Unity itself says Mesh LOD does not replace LOD groups. The author's guidance: use Mesh LOD for small props and background objects, and traditional LODs where the silhouette matters.

## 6. Unreal's Nanite: built for fidelity

Nanite aims for detail without compromise and works on clusters rather than whole meshes:
1. **Clustering:** at import, the mesh is cut into clusters of up to 128 triangles.
2. **Simplifying groups:** groups of about four neighbouring clusters are merged and simplified with a quadric-error edge-collapse algorithm until the triangle count halves.
3. **Locking boundaries:** vertices on a group's outer edges never move, so no gaps can open between groups.
4. **Building a hierarchy:** the simplified group is re-cut into new clusters, and the process repeats until the model is fully simplified.
5. **Rendering:** at runtime each cluster is chosen at the detail its distance calls for. Different parts of one model can use different levels at once without holes.

The cost is streaming: geometry lives on disk and depends on fast SSDs feeding video memory, which adds latency. That is one reason Nanite isn't available on mobile or on lower-memory handheld consoles.

**Draws on:** the talk "A Deep Dive into Nanite Virtualized Geometry" (Epic Games); he says the link is in the description.

## 7. Quadric Error Metrics (QEM)

QEM, introduced by Michael Garland and Paul Heckbert in 1997, still powers many LOD generators, including Nanite's. It is an edge-collapse method:
- Each vertex stores an error matrix built from the planes of its surrounding triangles.
- For every edge, the algorithm calculates how much the surface would distort if its two vertices merged, and the best position for the merged vertex.
- It collapses the lowest-error edges first. Each collapse usually removes one vertex and two triangles.
- The merged vertex combines its parents' matrices, so it keeps a record of the original surface shape.
- This repeats until the target triangle count is reached.

**Draws on:** Garland and Heckbert, "Surface Simplification Using Quadric Error Metrics" (1997).

## 8. Paid Asset Store tools built on free code

The author studied the open-source **UnityMeshSimplifier** repository (a C# port of Fast Quadric Mesh Simplification, MIT-licensed). He criticises it for commercial use:
- **Wasteful LOD chains:** each LOD is simplified from the original again (1 → 0.75, then 1 → 0.5, and so on) instead of in one pass, saving intermediate stages.
- **Global rebuilds:** it periodically rebuilds all vertex–triangle links across the whole mesh instead of updating them locally.
- **Old memory handling:** a custom resizable-array class and unnecessary allocations, and no use of Unity's Burst compiler or Job System.

He says several top-selling LOD assets use this repository at their core, and that you can spot it by the same legacy resizable-array class in the package contents. He stresses that the MIT licence allows this, that the publishers may have changed it heavily, and that he isn't accusing anyone. He blurred the publishers' names.

**Draws on:** the UnityMeshSimplifier repository on GitHub and the original Fast Quadric Mesh Simplification (C++).

## 9. Benchmark: UnityMeshSimplifier versus his Magic LOD

- **Quality test** (2.1 million triangles, target 10%):
  - UnityMeshSimplifier tore the mesh with default settings. With "preserve border edges" it looked acceptable for distant LODs but got stuck around 30% of the triangles, even with more iterations or higher aggressiveness. He explains why: the "fast" variant collapses every edge under a rising error threshold instead of always picking the lowest-error edge, which trades accuracy for speed.
  - Magic LOD reached 10% with a near-invisible transition.
- **Speed test** (30 million triangles):
  - Magic LOD took about 50 seconds.
  - UnityMeshSimplifier took roughly 40 minutes and only got down to about 37%.

He stresses that time matters in production, because you regenerate LODs constantly.

---

## Notes

- **Bias:** this is a promotional video. The benchmark compares his own tool with a free one, and the speed figure comes from a single scene.
- **For VR on standalone headsets (my note):** Mesh LOD's memory savings make it attractive for static props. For anything where the silhouette matters, and for skinned characters, traditional LOD groups remain the safer choice.
