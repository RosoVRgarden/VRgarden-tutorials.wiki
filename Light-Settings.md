# Light Settings

If you are new to the light settings, have a look at the following tutorial [Lightmapping](https://www.youtube.com/watch?v=Dv2CtcvkA4Q).

## Real-time vs Mixed Lighting

Realtime GI generates real-time lightmaps that give bounced light on static objects. Indirect Resolution sets their detail.

<p align="left"><img src="images/scene.jpg"/></p>

In Mixed Lighting, the lighting mode decides what gets baked and controls how baked lighting works with dynamic objects.
- Shadowmask: best quality, with real-time shadows close up and baked shadows further away.
- Subtractive: cheapest, supports only one main directional light, and suits mobile devices.
- Baked Indirect: bakes only the bounced light and keeps direct light real-time, so you get soft bounce light while lights stay responsive.

### Baked indirect
	•	Direct lighting is real time
	•	Indirect GI is baked
	•	Good for scenes with moving lights
	•	Moderate cost

### Shadowmask (recommended)
	•	Mixed lights contribute baked shadows at distance
	•	Real-time shadows close to the camera
	•	Best compromise for large dynamic environments


## Lightmapping Settings

The important settings are direct samples, indirect samples, environment samples and bounces (min–max).

**1. Direct Samples**

Number of rays used for direct lighting. Affects the clarity of baked shadows from static lights.

	•	32–64 is enough for most projects
	•	Increase if you see noise in baked shadows

**2. Indirect Samples**

Number of rays used to compute bounced light (Low = noisy / High = smooth)

	•	VR/mobile: 32–128
	•	PC: 256–512
	•	High-end: 500–2000+

**3. Environment Samples**

Used for sampling the skybox/environment lighting. Higher values reduce noise.
Typical values: 32–128.

**4. Bounces**

Number of indirect light bounces. More bounces = more realistic global illumination.
2–4 is usually enough, 5–10 for interiors with bright walls.

In VR, a value around 2–3 is usually sufficient for performance.

## Lightmap Resolution and Padding

Number of texels per meter for baked lighting. Higher resolution means sharper baked shadows and GI detail, but higher memory and longer bake times. Typical values:

	•	VR or mobile: 20–40 texels per meter
	•	PC/console: 40–60
	•	High-end close-up interior: 80–120

**1. Lightmap Padding**

Spacing between objects in the lightmap atlas. Higher padding helps avoid light bleeding, especially for emissive or bright surfaces: 2–4 is typical.

**2. Max Lightmap Size**

The resolution of each lightmap texture. Larger maps mean fewer maps but more memory per map.
Common values:

	•	1024 or 2048 for VR/high performance
	•	4096 for large scenes with high detail

**3. Ambient Occlusion (AO)**

Adds per-vertex or per-texel AO to the lightmap. AO in the lightmap adds depth but can be overdone easily.

	•	Factor = AO intensity
	•	Max distance = range of AO shadowing

**4. Compression**

Lightmaps are often stored in compressed formats (BC6H for HDR). Compression saves memory but may soften some lighting details. Usually safe to leave on.

**5. Lightmap Parameters** (advanced profiles)

This is a special asset that stores detailed bake settings such as backface tolerance, antialiasing, modelling tolerance, pushoff, filtering (Gaussian or A-trous). You can assign different parameters to different objects (for example, high quality for walls, low quality for small props).

## What is baked? What stays real time?

Baked (lightmap):
- Indirect light
- Bounce light
- Soft shadows
- Occlusion
- Emissive light
- Static light contributions

Real time:
- Moving lights
- Moving objects
- Real-time shadows (depending on shadowmask/subtractive mode)

## Rendering Paths

In URP, there are different **rendering paths** that you can change in **Assets>Settings>URP-HighFidelity-Renderer**. The MSAA (anti-aliasing) is quite important in VR, so don't forget to turn it on in **Assets>Settings>URP-HighFidelity**. The main difference between Forward and Forward+ is the number of lights; try to bake them.

| Rendering path | Best for | Lights | MSAA | Transparency | VR friendly | Cost |
|----------------|----------|--------|------|--------------|-------------|------|
| Forward        | VR mobile | Few | Yes | Excellent | Yes | Low |
| Forward+       | VR PCVR, Indoor scenes | Many | Partial | Excellent | Mixed | Medium |
| Deferred       | PC/console realism | Many | No | Mixed | No | High memory |

## Resources

Unity has published an in-depth tutorial on [URP for Unity 6](https://www.youtube.com/watch?v=HCXCmHgV7Sk)
