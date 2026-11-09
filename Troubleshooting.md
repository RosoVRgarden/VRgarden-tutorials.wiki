# Lightmapping Troubleshooting Guide

Kristijonas_unity, a former Unity employee, wrote a [troubleshooting guide](https://discussions.unity.com/t/lightmapping-troubleshooting-guide/895352) to help developers get the most out of Baked Global Illumination (GI) in the Unity Editor. He explains some of the most common lightmapping problems and their solutions, with images and links to the relevant pages of the [Unity Manual](https://docs.unity3d.com/Manual/index.html).

Based on this guide, I have built two tools, the first check your Lighting setting, open **Tools › VRgarden › Lighting Check** to find most of these problems automatically and the second checks an imported FBX, select it and open **Tools › VRgarden › Model Lightmap Check** or right-click the FBX › VRgarden › Check Model for Lightmapping.

## Where to find things

| Setting | Where |
|---|---|
| Bake settings, Generate Lighting, Clear Baked Data | Window › Rendering › **Lighting > Scene** |
| Light mode (Realtime / Mixed / Baked), Indirect Multiplier | Window › Rendering › **Lighting > Scene** |
| Contribute GI, Reflection Probe Static | Inspector › **Static Menu** |
| Lightmap UVs for models | Model import settings › **Generate Lightmap UVs** |
| Debug views (UV Overlap, Texel Validity, Light Overlap…) | Scene view › draw mode menu (top left) |

## Lightmaps

| Problem | Likely cause | What to do | Lighting Check |
|---|---|---|:-:|
| **Nothing is baked** | Objects not static, no Baked/Mixed lights, Baked GI off, Bounces or Indirect Intensity at 0 | Tick *Contribute GI* on non-moving objects, set lights to Baked or Mixed, create a Lighting Settings asset and turn on Baked GI | ✔ |
| **Some objects stay dark** | Moving objects without light probes; metal without reflection probes; pure black materials | Add a Light Probe Group and Reflection Probes; keep base colours above ~RGB 50 | ✔ |
| **Emissive surfaces don't light the room** | Material GI not set to Baked, no Bloom | Material › Global Illumination: *Baked*; add Bloom for the glow | ✔ |
| **Normal maps look flat** | Non-directional lightmaps | Directional Mode: *Directional*; use Mixed lights for full detail | ✔ |
| **No shiny highlights** | Baked lights have no specular | Use Mixed lights, or a reflection probe with an emissive "fake light" sphere | – |
| **Lights flicker or vanish** | Too many per-pixel lights (Forward) | Raise the per-object light limit, set key lights to *Important*, or use Forward+/Deferred | – |
| **Mixed light behaves like Baked** | Shadowmask allows 4 overlapping Mixed lights; Subtractive only shadows the sun | Check the *Light Overlap* view, reduce Range, or bake some lights | ✔ |
| **Odd ambient colour (blue shadows)** | The sky adds ambient light automatically | Lower the environment intensity or use a Colour source; turn off Auto Generate and bake manually | ✔ |
| **Blotchy / garbled lightmaps** | Missing or overlapping lightmap UVs | *Generate Lightmap UVs* on the model; custom UVs go in UV1 | ✔ |
| **Visible seams** | Separate UV islands, little padding, strong filtering | *Stitch Seams*, merge meshes, raise Lightmap Padding | ✔ |
| **Blurry lightmaps** | Too few texels per metre, stretched objects | Raise Lightmap Resolution or *Scale In Lightmap*; avoid non-uniform scale | ✔ |
| **Stair-stepped shadows** | Resolution too low for sharp shadows | Raise Baked Shadow Angle/Radius and Direct Samples; use filtering | ✔ |
| **Noise / grain** | Too few samples (the lightmapper is a path tracer) | Raise Direct, Indirect or Environment Samples; use a denoiser | ✔ |
| **Bright speckles (fireflies)** | Small, very bright light sources near surfaces | More indirect samples, denoiser, no baked GI on tiny emitters, move lights out of meshes | ✔ |
| **Black spots / invalid texels** | Back faces visible, open meshes, far from origin | Fix normals, close meshes, *Render Face: Both* on thin objects, stay near 0,0,0 | ✔ |
| **Smeared or blotchy denoising** | Too few samples for the denoiser | At least 256 samples; try another denoiser or filter | ✔ |
| **Light or shadow leaking** | One texel covers a lit and a dark area; strong blur | Higher resolution, less Gaussian blur, walls with thickness, no props through walls | ✔ |
| **Banding / blocky lightmaps** | Low-quality compression | Lightmap Compression: *Normal* or *High Quality* | ✔ |

## Light probes

| Problem | Likely cause | What to do | Lighting Check |
|---|---|---|:-:|
| **Strange shading on probe-lit objects (ringing)** | Very strong baked light makes probe values overshoot | Keep *Remove Ringing* ticked on the Light Probe Group (it blurs a little); lower the light's intensity, or use Mixed lights | – |
| **Probe-lit object too bright or too dark (leaking)** | Too few probes: a probe from a bright area lights an object in a dark one | Add probes around the object and on both sides of walls (two rows each side); use *Anchor Override* on the renderer; Light Probe Proxy Volume for large objects (runtime cost) | ✔ (no probes) |
| **Objects flicker as they move between probes (noise)** | Too few samples per probe | Raise *Light Probe Sample Multiplier* in the Lighting window (e.g. 1 → 32). If it's missing: Project Settings › Graphics › untick *Use legacy Light Probe sample counts* | – |
| **Wrong probe lighting after loading scenes** | Probes of unloaded scenes are still used | Call `LightProbes.Tetrahedralize()` after loading or unloading; or keep probes only in the scenes that are loaded additively | – |

## Faster bakes

| What slows the bake | What to do |
|---|---|
| **Lightmap Resolution** (time grows with the square) | Keep it as low as looks good; check *Occupied Texels* in the Lighting window: about 1 million bakes fast, 8 million or more is slow |
| **Samples and Bounces** | Keep Direct/Indirect/Environment samples low while testing; time grows with each bounce |
| **Filtering / denoising** | *None* while testing, a denoiser for the final bake |
| **Progressive Updates** | On while testing (bakes only what you see), off for the final bake |
| **Realtime GI** | Leave it off unless you really need it |
| **Small props, hidden geometry, LODs** | Light small props with probes (*Contribute GI* on, *Receive GI: Light Probes*); don't bake hidden faces; lightmap only LOD0 |
| **Many or far-apart baked lights (CPU lightmapper)** | Use fewer baked lights, keep them grouped, or use the GPU lightmapper |

## VRgarden notes

- The **sun is Realtime** (moved by the Sun Controller). Don't bake it, or it freezes at one position.
- **Lamps are Baked** with soft shadows; they cost nothing at runtime but can't be switched or moved in Play mode.
- **Moving objects** (hands, crank, cubes) get baked light from the **Light Probe Group**.
- **SSAO** is on in `PC_Renderer`; turn it off there if the VR frame rate drops.
- After changing a light's mode or moving static objects: **Generate Lighting** again.


