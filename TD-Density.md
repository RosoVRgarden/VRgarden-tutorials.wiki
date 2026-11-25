# Texel Density Checker

## Key concepts

In VRGarden version 6.3-1, there is a Unity portal of [Ivan Vostrikov](https://mrven.artstation.com/) [Texel Density Checker](https://github.com/mrven/Blender-Texel-Density-Checker). This page explains what is it and what it does.

### UV (UV mapping)

A 3D model is textured by flattening its surface onto a 2D image, like unfolding a cardboard box. The 2D coordinates of this flattened layout are called **U** (horizontal) and **V** (vertical), to avoid confusion with the X, Y, Z axes of 3D space. The square from 0 to 1 in U and V is called **UV space**; it covers the whole texture image.

**UV Space (%)** is the share of that square that the selected faces occupy. 25 % means the faces use a quarter of the texture's pixels. Values above 100 % mean the UVs overlap, repeat (tile) the texture, or extend outside the square.

### UV islands (UV shells)

When a surface is unfolded it has to be cut along **seams**. Each connected piece of the flattened layout is a **UV island** (called a UV shell in Maya and other tools). A cube is often unfolded into six islands, one per face; a character might have islands for the head, arms, torso, and so on. Islands are the natural unit for scaling and arranging UVs, which is why the tool can measure, select and colour them one by one.

### Texel density (TD)

A **texel** is a pixel of a texture as it appears on the surface of a model. **Texel density** is how many texels cover a given real-world length of the model, written for example as *px/cm* or *px/m*.

It depends on three things:

- **the texture resolution** (for example 512 × 512 or 2048 × 2048),
- **the UV area** the faces take up in the texture,
- **the real size** of those faces in the 3D scene.

For example, a 1 m wall that uses the full width of a 1024 px texture has a density of 1024 px/m (10.24 px/cm). If a 2 m wall uses the same texture area, the same 1024 pixels are stretched over twice the length, so its density halves to 512 px/m.

## Why a texel density checker matters

- **Visual consistency.** If neighbouring objects have different densities, one looks sharp and the next looks blurry or pixelated, even when both use high-resolution textures. Viewers notice this mismatch immediately, especially in real-time scenes, VR and architectural walkthroughs where you can walk right up to surfaces.
- **Efficient use of memory.** Textures are usually the largest part of a scene's memory and download size. Matching density to how closely an object will be seen avoids wasting pixels on small or distant objects, and avoids starving large or close-up ones.
- **Better UV layouts.** Checking UV space and islands shows unused areas of the texture, islands that are too small or too large, and distortion where the texture is stretched.
- **Teamwork and pipelines.** Studios agree on a target density (for example 5.12 px/cm, or 512 px/m) so that assets made by different people, in different programs, fit together without retexturing.
- **Speed.** Measuring and fixing density by eye is slow and inaccurate. The tool reports exact numbers, rescales islands to a target in one click, copies density between objects, and colours the model so problems are visible at a glance.

## 1. Calculate Texel Density

Measures the texel density of the selected UV shells, so texture resolution stays consistent across models.

- **Units**: px/cm, px/m, px/in or px/ft
- **Texture Size**: preset sizes (for example 512px) or a custom size
- **Selected Faces**: toggle to measure only the selected faces
- **UV Space**: read-out of the UV area used, in %
- **Density**: read-out of the texel density in the chosen unit
- **Calculate TD**: runs the measurement
- **Calc → Set Value**: copies the measured density into the Set TD field
- **Calc → Select Value**: copies the measured value into the Select field

## 2. Set Texel Density

Scales UV islands uniformly to match a target texel density, for optimised UV layouts.

- **Set TD**: target density value
- **Set Method**: *Each* (every island separately) or *Average* (the whole selection together)
- **Scale Anchor**: pivot for scaling (for example *Selection*)
- **Set TD**: applies the target
- **Preset buttons**: 20.48 · 10.24 · 5.12 · 2.56 · 1.28 · 0.64 (px/cm)
- **Half TD / Double TD**: halves or doubles the current density
- **TD from Active to Others**: copies the active object's density to the other selected objects

## 3. Checker Material

Assigns a seamless checker material, so distortion, scale and texel consistency can be checked directly in the viewport.

- **Checker Method**: *Replace* or *Store and Replace* (keeps the original materials)
- **Checker Type**: for example *Color Grid* (lettered/numbered cells) or a grey checker
- **UV Scale**: tiling of the checker (for example 4.0)
- **Assign Checker Material**: applies the checker
- **Restore Materials**: puts the stored original materials back
- **Clear Stored Materials**: discards the stored originals

## 4. Visualization of TD / UV / Islands

Bakes TD or UV information into vertex colours as RGB gradients; the included checker material displays this data in the viewport.

- **Bake VC Mode**: for example *Texel (by Face)* or *UV Islands*
- **Auto Min/Max Value**: sets the gradient range automatically
- **Min TD Value / Max TD Value**: manual gradient range (for example 0.64 to 10.24)
- **Show Gradient**: shows a colour legend in the viewport
- **Texel Density to VC**: bakes the visualisation
- **Clear TD Vertex Colors**: removes the bake

## 5. Select Polygons by TD / UV Space

Finds geometry based on its texel density or UV area.

- **Select**: for example *Faces (by Texel)*
- **Select Type**: for example *Greater Than*
- **Texel**: the value to compare against (for example 29.2 px/cm)
- **Select Faces By TD**: selects the matching faces
