How to turn on the main new features of Unity 6.7 LTS in a URP project: real-time bounced lighting (Surface Cache GI), built-in screen-space reflections and GTAO ambient occlusion.

## 1. Surface Cache GI – real-time bounced light (0:26)

Light now bounces onto nearby surfaces without baking. For example, a moving flashlight also lights the walls around its beam, and the bounce updates as it moves.

1. **Project Settings > Player:** turn off **Static Batching**.
2. In your **Universal Renderer Data** asset, click **Add Renderer Feature > Surface Cache Global Illumination**.
3. **Project Settings > Graphics:** set **Default Mesh Buffer Target** to **Raw**.
4. On your **Global Volume**, add the **Surface Cache Global Illumination** override and set **State** to **Enabled**.

Check Unity's documentation for the hardware requirements, settings and limitations before using it in a VR project.

## 2. Screen Space Reflections (0:57)

URP now has its own screen-space reflections, including reflections of moving objects.

1. In your URP Renderer, add the **Screen Space Reflection** renderer feature.
2. Use a **smooth material** that supports SSR (a polished floor or water, for example).
3. To adjust the settings, add a **Screen Space Reflection** override to the Global Volume.

**Limitation:** only what is visible on screen can be reflected. If you look down at the floor, reflections fade as the reflected objects leave the view.

## 3. GTAO – Ground Truth Ambient Occlusion (1:41)

More accurate contact shadows in corners and where objects meet, with less over-darkening than the older SSAO.

1. Make sure the **Screen Space Ambient Occlusion** renderer feature is on your URP Renderer.
2. In the Global Volume's **Screen Space Ambient Occlusion** override, set **Mode** to **GTAO**.

---

## Quick reference

| Feature | Renderer feature | Volume override | Other setting |
|---|---|---|---|
| Surface Cache GI | Surface Cache Global Illumination | Surface Cache Global Illumination (State: Enabled) | Static Batching off; Default Mesh Buffer Target: Raw |
| Screen Space Reflections | Screen Space Reflection | Screen Space Reflection | Smooth, SSR-compatible material |
| GTAO | Screen Space Ambient Occlusion | Screen Space Ambient Occlusion (Mode: GTAO) | — |

## Further reading

- [Unity 6.7 LTS is now available](https://unity.com/blog/unity-6.7-lts-is-now-available) (Unity blog)
