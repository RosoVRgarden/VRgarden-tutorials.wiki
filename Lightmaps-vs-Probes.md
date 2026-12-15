Receive Global Illumination setting (in the Mesh Renderer, once Contribute Global Illumination is ticked) decides where it gets its baked indirect light from: Lightmaps or Light Probes.

Lightmaps: the bounced light is baked into a texture laid over the object's surface.

Light Probes: the object is lit from a few sample points placed in the scene (a Light Probe Group). Unity blends the nearest probes to give the whole object one smooth lighting value.

## Large, static objects

Use it for large, static objects whose lighting changes across their surface: floors, walls, terrain, buildings, big rocks.
Why: it captures detailed lighting, such as soft shadows, colour bleeding and darker corners where surfaces meet.
Cost: it needs clean lightmap UVs (tick Generate Lightmap UVs in the model's import settings), increases bake time, and takes texture memory. The bigger the object and the higher its Scale in Lightmap, the more space it uses.

## Small or detailed objects

Use it for small or detailed objects: plants, grass, props, furniture details, anything with many small parts or no good UVs.
Why: there's no texture cost, no UVs are needed, and the bake is faster. The objects still match the lighting around them, and many small objects stay cheap.
Cost: there's no shading detail across the surface. A long object can look wrong if its lighting changes along its length, like a bench half in shadow. You also have to place probes where the objects are.

## How to choose for prefabs:

Big, flat or architectural objects get Lightmaps.
Small, numerous or high-detail objects get Light Probes. This is especially true for vegetation and props, which would fill the lightmap with tiny, low-quality islands.
Moving objects always use probes (they are not static)

Tool: [receive-gi-switcher](https://assetstore.unity.com/packages/tools/utilities/receive-gi-switcher-305219)