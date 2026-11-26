# Turning a Facade into a Texture

A practical guide to turning a building facade into a texture for real-time 3D and VR (Unity, Unreal, Blender). There are two starting points:

- **A. From a photograph** of a real building
- **B. From a 3D model** you already have (Rhino, Blender, etc.)

Both end in the same place: a set of PBR texture maps (colour, normal, height, roughness, AO) applied to a simple surface in your scene.

---

## Software overview

All tools below are suggestions; most steps can be done with several of them.

| Task | Suggested software | Platform | Cost |
|---|---|---|---|
| Photo stitching | [Hugin](https://hugin.sourceforge.io/), [Adobe Photoshop](https://www.adobe.com/products/photoshop.html) (Photomerge) | Mac & PC | Free / Paid |
| Perspective correction & clean-up | [GIMP](https://www.gimp.org/), [Adobe Photoshop](https://www.adobe.com/products/photoshop.html) | Mac & PC | Free / Paid |
| PBR maps from a photo (recommended) | [DeepBump](https://github.com/HugoTini/DeepBump) add-on for [Blender](https://www.blender.org/) | Mac & PC | Free |
| PBR maps, node-based | [Material Maker](https://www.materialmaker.org/) | Mac & PC | Free |
| PBR maps, in the browser | [NormalMap-Online](https://cpetry.github.io/NormalMap-Online/) | Browser | Free |
| PBR maps, standalone | [Materialize](https://boundingboxsoftware.com/materialize/) | PC only | Free |
| AI photo-to-material | [ArmorLab](https://armory3d.org/lab/) (being merged into [ArmorPaint](https://armorpaint.org/)) | Mac & PC | Paid |
| AI photo-to-material | [Texturity PBR](https://www.belightsoft.com/products/texturity/) | Mac only | Paid |
| Seamless tiling + PBR maps | [PixPlant](https://www.pixplant.com/) (latest version PC; older version on Mac) | Mac & PC | Paid |
| All-in-one reference tool | [Adobe Substance 3D Sampler](https://www.adobe.com/products/substance3d/apps/sampler.html) | Mac & PC | Paid |
| Baking from a 3D model | [Blender](https://www.blender.org/), [Rhino](https://www.rhino3d.com/) | Mac & PC | Free / Paid |
| Real-time engine | [Unity](https://unity.com/) | Mac & PC | Free tier |

**Recommended free pipeline:** GIMP or Photoshop → Blender + DeepBump → Unity.

---

## A. From a photograph

### 1. Shoot the facade

- Stand as square-on to the facade as possible. Use a longer focal length and step back rather than shooting wide up close, which adds distortion.
- Prefer **overcast light**: no hard shadows, no strong highlights.
- Shoot at the highest resolution available; RAW if possible.
- For long facades, take overlapping shots (about 30% overlap) and stitch them later in Hugin or Photoshop (*File → Automate → Photomerge*).
- Measure, or estimate from bricks, floors or window bays, the **real width and height** of the area you are capturing. You will need it in step 2.

### 2. Correct the perspective

The goal is a flat, orthographic image, as if seen from infinitely far away.

- **Photoshop:** *Perspective Crop Tool*, or *Edit → Perspective Warp*. Alternatively *Filter → Lens Correction* to remove barrel distortion first.
- **GIMP:** *Tools → Transform Tools → Perspective*.

Click the four corners of a known rectangle (the building outline, a window bay, a floor slab), then pull them square. Finally, resize the image so its **aspect ratio matches the real dimensions** you measured.

### 3. Clean up the image

- Remove trees, cars, people, wires and signs with *Content-Aware Fill* (Photoshop), *Heal Selection* (GIMP) or the clone stamp.
- **De-light the image:** even out shadows, gradients and reflections. A texture should hold colour information only; baked-in lighting will conflict with the lighting in your 3D scene. Useful techniques:
  - *Shadows/Highlights* adjustment to lift dark areas.
  - High-pass method: duplicate the layer, apply a strong Gaussian blur, invert it and set it to *Linear Light* or *Overlay* at low opacity to flatten large lighting gradients.

### 4. Make it tileable (if needed)

Instead of one huge image of the whole facade, it is often better to isolate **one repeating module** (e.g. one bay × one floor) and tile it. This saves texture memory, which matters in VR.

1. Crop exactly one module.
2. Apply *Filter → Other → Offset* (Photoshop) or *Filters → Map → Tile Seamless / Offset* (GIMP) to move the seams to the centre.
3. Clone or heal the visible seams.
4. Test by tiling the image 3×3 and looking for repeating artefacts.

PixPlant can automate this step.

### 5. Generate the PBR maps

From the cleaned colour image (albedo), generate:

| Map | What it does |
|---|---|
| **Albedo / Base colour** | The cleaned photo itself |
| **Normal** | Fakes surface relief (joints, mouldings, recesses) under lighting |
| **Height / Displacement** | Depth information; used for parallax or actual displacement |
| **Ambient Occlusion (AO)** | Darkens crevices and corners |
| **Roughness** | Controls shininess: glass is smooth, render and brick are rough |

#### Recommended: DeepBump in Blender

[DeepBump](https://github.com/HugoTini/DeepBump) is a free, machine-learning add-on that generates normal and height maps from a single photo.

1. Download DeepBump as a ZIP from GitHub.
2. In Blender: *Edit → Preferences → Add-ons → Install from disk*, select the ZIP, and enable it.
3. In the add-on preferences, click **Install dependencies** (needs an internet connection; on PC you may need to run Blender as administrator for this step).
4. Create a plane, add a material, and load your facade image in an *Image Texture* node.
5. Open the *Shader Editor*, select the image node, and in the side panel (*N*) open the **DeepBump** tab.
6. Generate the **normal map**, then the **height map** from the normal map.
7. Save the generated images (*Image → Save As*) as PNG or TIFF.

#### Roughness and AO without extra software

In Blender's Shader Editor:

- **Roughness:** feed the albedo through a *Separate Color* or *RGB to BW* node, then a *ColorRamp*. Make glass areas dark (smooth) and wall areas light (rough).
- **AO:** apply the height map as displacement on a subdivided plane and bake *Ambient Occlusion* in Cycles.
- Bake each to an image: *Render Properties → Bake*.

#### Alternatives

- [Material Maker](https://www.materialmaker.org/): load the photo into a node graph and derive all maps. Good if you want fine control. Mac & PC.
- [NormalMap-Online](https://cpetry.github.io/NormalMap-Online/): drag and drop in the browser; quick normal, displacement, AO and specular maps. Good for students and quick tests.
- [Materialize](https://boundingboxsoftware.com/materialize/): excellent free standalone tool. PC only.
- [ArmorLab](https://armory3d.org/lab/): AI extraction of base colour, height, normal, AO and roughness in one go. Closest in spirit to Substance Sampler.

### 6. Export

- Use **power-of-two sizes**: 1024, 2048 or 4096 px. This ensures proper mipmapping and compression in game engines.
- Save albedo as JPG/PNG; save normal and height as **PNG or TIFF** (16-bit for height if possible).
- Name files consistently, e.g. `facade_brick_albedo.png`, `facade_brick_normal.png`, `facade_brick_height.png`, `facade_brick_roughness.png`.

---

## B. From a 3D model

If the facade already exists as detailed geometry, you can **bake** that detail onto a simple, lightweight plane: ideal for VR, where polygon count matters.

### In Blender

1. Import the detailed facade model (from Rhino: export as OBJ or FBX).
2. Create a **low-poly plane** just in front of the facade, covering it exactly. UV-unwrap it (*U → Unwrap*).
3. Give the plane a material with an empty *Image Texture* node (new image, e.g. 4096×4096). Keep that node selected.
4. Switch the render engine to **Cycles**.
5. Select the detailed facade first, then Shift-select the plane (so the plane is *active*).
6. In *Render Properties → Bake*, enable **Selected to Active** and set a small *Extrusion* / *Max Ray Distance*.
7. Bake, in turn:
   - **Normal**: mullions, mouldings and recesses become surface relief.
   - **Ambient Occlusion**
   - **Diffuse** (colour only: untick *Direct* and *Indirect*) if the model has materials.
8. Save each baked image after baking.

### In Rhino

For a quick colour or line-drawing texture rather than full PBR:

1. Set a **Front** (or other orthographic) view aligned with the facade.
2. Choose a flat display mode (e.g. *Rendered* with no shadows, or *Technical* / *Pen* for a drawing look).
3. Run **ViewCaptureToFile** at high resolution; set the size to match the facade's proportions.
4. For a pure line drawing, use **Make2D**, then capture or export it.

You can then use that image as the albedo and generate the other maps as in step A5.

---

## Using the texture in Unity

1. Import all maps into your *Assets* folder.
2. Select the **normal map** and set *Texture Type → Normal map* in the Inspector.
3. Set roughness, height and AO maps to *sRGB (Color Texture)* **off**.
4. Create a material (*URP → Lit* if using the Universal Render Pipeline) and assign:
   - *Base Map* → albedo
   - *Normal Map* → normal
   - *Height Map* → height (enables parallax)
   - *Occlusion Map* → AO
   - Roughness: URP uses *Smoothness*, the inverse of roughness. Invert the roughness map (in GIMP/Photoshop) and pack it into the alpha channel of the metallic map, or of the albedo, depending on the *Smoothness Source* setting.
5. Apply the material to a plane or wall and set **Tiling** so one repeat equals the module's real size in metres.

### Tips for VR

- Keep textures at 2048 px where possible; use 4096 only for hero facades seen up close.
- Enable **mipmaps** and use texture compression (ASTC for standalone headsets).
- For windows that look deep without modelling rooms, look for **interior mapping** (also called *fake interior*) shaders.
- Avoid baked lighting in the albedo (see step A3): it breaks as soon as scene lighting changes.

---

## Summary

| Starting point | Workflow |
|---|---|
| **Photo** | Shoot square-on → correct perspective → clean & de-light → isolate a tileable module → generate PBR maps (DeepBump) → export → Unity material |
| **3D model** | Import detailed facade → low-poly plane → bake normal / AO / colour in Blender (Selected to Active) → Unity material |
