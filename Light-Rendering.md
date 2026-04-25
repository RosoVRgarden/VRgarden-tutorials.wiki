# Unity Rendering Paths: Forward, Forward+, and Deferred

Forward, Forward+, and Deferred are different rendering paths. You find them in **Assets > Settings > PC_Renderer**. They mainly decide how lights are calculated and how much lighting complexity your scene can handle. I recommend using Forward+ if your platform supports it. Use Forward if you need maximum compatibility. Use Deferred only for complex, mostly opaque, light-heavy desktop scenes.

For VR, it is usually better to start with Forward or Forward+

Deferred should usually be avoided unless you are targeting powerful PC VR and have a strong reason, such as many dynamic lights in an indoor architectural scene.

| Situation | |
|---|---|
| Standalone VR headset | Forward |
| PC VR with moderate lighting | Forward+ |
| PC VR with many dynamic interior lights | Test Forward+ first, then compare Deferred |
| Many point lights in a desktop walkthrough | Deferred or Forward+ |


## Forward Rendering

Forward rendering draws each object and calculates lighting while the object is being rendered. This is the traditional and most compatible option and it's good for VR, mobile, stylised scenes, outdoor scenes, simple lighting, transparent materials, water, and vegetation.

```text
Object → material/shader → lights → final pixels
```

| Strength | |
|---|---|
| Best compatibility | Works well with most shaders, transparency, VR, mobile, and many platforms. |
| Good for simple lighting | Efficient when you only have a few lights. |
| Better for transparent objects | Transparency is naturally handled in forward rendering. |
| Often good for VR | Especially when performance and compatibility matter. |

| Weakness | |
|---|---|
| Many lights become expensive | Each object may need to calculate several lights. |
| Light limits | In URP, standard Forward has limits on how many additional lights affect each object. |
| Less efficient for complex indoor lighting | Many point lights or spotlights can become costly. |

### 

## Forward+ Rendering

Forward+ is a more modern version of forward rendering.

It keeps the compatibility benefits of forward rendering but improves how lights are handled. Instead of every object checking many lights, the screen is divided into tiles or clusters, and Unity determines which lights affect each region. **Good for** VR/desktop scenes with more lights, architectural scenes, mixed indoor/outdoor spaces, and projects needing many lights while keeping forward compatibility.

```text
Screen divided into zones → each zone gets a list of relevant lights → forward rendering uses that list
```

| Strength | |
|---|---|
| Handles more lights than standard Forward | Better for scenes with many point lights or spotlights. |
| Still forward-based | Better compatibility with materials, transparency, and some VR workflows. |
| More efficient light culling | Lights are organised spatially rather than per object. |
| Often a good middle ground | Better lighting capacity without going fully deferred. |

| Weakness | |
|---|---|
| Not always supported on every platform | Depends on Unity version, URP version, and target hardware. |
| Slightly more complex internally | May not always outperform Forward in very simple scenes. |
| Still not identical to Deferred | Deferred can still be better for very light-heavy opaque scenes. |

## Deferred Rendering

Deferred rendering separates geometry rendering from lighting. It first renders information about the scene into buffers, often called G-buffers (position/depth, normals, albedo, metallic, smoothness). It's good for PC/console games, indoor scenes, many dynamic lights, and architectural visualisation on desktop.

Lighting is then calculated afterwards using those buffers.

```text
Objects → G-buffer → lights → final image
```

| Strength | |
|---|---|
| Handles many lights better | Especially many small point lights or spotlights. |
| Good for complex scenes | Useful for indoor environments with many dynamic lights. |
| Lighting cost depends more on screen area | It depends less on how many objects are affected. |
| Good for desktop/console | More suitable for powerful hardware. |

| Weakness | |
|---|---|
| More memory use | G-buffers consume GPU memory. |
| Transparency still needs forward rendering | Transparent objects are usually rendered in a separate forward pass. |
| Can be less ideal for VR | Higher memory bandwidth and compatibility issues. |
| MSAA support is limited or unavailable | This matters a lot in VR, where MSAA is often useful. |
| More expensive on tile-based mobile GPUs | Usually not ideal for mobile or standalone VR. |

## Simple Comparison

| Rendering path | Best use | Main advantage | Main weakness |
|---|---|---|---|
| Forward | VR, mobile, simple lighting | Compatible and efficient with few lights | Many lights are expensive |
| Forward+ | VR/desktop with more lights | More lights while staying forward-based | Platform/version support varies |
| Deferred | Desktop/console with many lights | Efficient with many dynamic lights | Higher memory cost, weaker transparency/MSAA support |

## More
[forward-vs-deferred](https://theknightsofu.com/forward-vs-deferred-rendering-paths-2/)

[deferred-vs-deferred+](https://docs.unity3d.com/6000.1/Documentation/Manual/urp/rendering/deferred-rendering-path-landing.html)

[forward-vs-forward+](https://docs.unity3d.com/6000.4/Documentation/Manual/urp/rendering/forward-rendering-paths.html)