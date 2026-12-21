# Optimising Unity project settings for Meta Quest

The settings Meta recommends for a Unity VR project on Quest headsets, and what each one does. The Quest is a mobile (Android) device, so these settings make a big difference to performance.

Based on the video [Optimize your Unity Game Settings for the Meta Quest](https://www.youtube.com/watch?v=swQFRKlgL24) by Fist Full of Shrimp (December 2022, Quest 2). ** A few recommendations have changed since then: Vulkan, the Android API levels, the Meta Quest build profile, and URP settings. They are marked **🆕 Unity 6** below. See also the [Unity 6 update](#unity-6-update) section at the end.

---

## 1. Install the Android module

The Quest runs Android, so Unity needs the Android build support.

In **Unity Hub › Installs**, click the ⚙️ next to your Unity version, then **Add modules**. Tick **Android Build Support** (with OpenJDK and Android SDK & NDK Tools) and click **Install**.

## 2. Switch the platform to Android

**File › Build Settings** (**File › Build Profiles** in Unity 6): select **Android** and click **Switch Platform**.

Set **Texture Compression** to **ASTC**. It is a newer compression format that handles a wider range of textures and makes the build smaller.

> 🆕 **Unity 6:** use the **Meta Quest** build profile. It applies Quest-friendly settings automatically, including Vulkan and the right Android API levels.

## 3. Rendering settings

**Edit › Project Settings › Player › Android tab › Other Settings › Rendering**

| Setting | Value | Why |
|---|---|---|
| **Color Space** | **Linear** | More realistic lighting than Gamma |
| **Graphics APIs** | Video: **OpenGLES3** only | Required for Linear in 2022 |
| | 🆕 **Unity 6: Vulkan** | Meta and Unity now recommend Vulkan, and some newer Quest features only work with it |
| **Multithreaded Rendering** | On | Moves graphics work onto its own CPU thread |
| **Static Batching** | On | Fewer draw calls |
| **Dynamic Batching** | On | Fewer draw calls for small moving objects |
| **Texture compression format** | **ASTC** | Same as in the build settings, set again to be safe |

## 4. Identification

Still under **Other Settings › Identification**:

- **Minimum API Level:** **Android 10 (API level 29)** or higher. Meta requires this.
- **Target API Level:** **Automatic (highest installed)**.

> 🆕 Meta's store now recommends a minimum of API 32 and a target of API 34. Check [Meta's manifest requirements](https://developers.meta.com/horizon/resources/publish-mobile-manifest/) before publishing.

## 5. Configuration

Under **Other Settings › Configuration**:

| Setting | Value | Why |
|---|---|---|
| **Scripting Backend** | **IL2CPP** | Converts C# to C++, then machine code: faster, and needed for ARM64 |
| **Target Architectures** | **ARM64** only (untick ARMv7) | The Meta Horizon Store accepts only 64-bit apps |
| **Install Location** | **Automatic** | Lets the headset choose where to install |

## 6. Stereo rendering: single pass

**Edit › Project Settings › XR Plug-in Management**, then the Android tab of your Quest plug-in:

Set **Stereo Rendering Mode** to **Multiview**.

- **Multi-pass:** draws the whole scene once for each eye. Expensive.
- **Multiview (single pass):** draws each object for both eyes at the same time, sharing the work. Much cheaper.

> 🆕 **Unity 6:** the video uses the old **Oculus** plug-in. New projects usually use **OpenXR** with the **Meta Quest** feature group. Its render mode setting (**Single Pass Instanced / Multi-view**) does the same job.

## 7. Quality settings

**Edit › Project Settings › Quality**: click **Add Quality Level** and name it **Quest**. Make it the default for Android.

| Setting | Value | Why |
|---|---|---|
| **Pixel Light Count** | **1** | Lights are very expensive; only the most important one is per-pixel |
| **Anti Aliasing** | **4x MSAA** | Smooth edges. VR needs it, because stereo rendering lowers the effective resolution |
| **Realtime Reflection Probes** | On | As Meta recommends |
| **Texture Quality** | **Full Res** | Keeps textures sharp |
| **Anisotropic Textures** | **Per Texture** | Sharper textures at an angle, only where you enable it, which saves GPU time |
| **Soft Particles** | Off | Saves GPU time |
| **Billboards Face Camera Position** | On | Billboards (such as distant trees) turn to face the camera |
| **Shadows** | **Hard shadows only**, or off | Soft shadows are expensive. Better still, bake shadows into lightmaps |

> 🆕 **URP:** pixel light count, MSAA and shadows are set in the **URP Asset**, not in the Quality window. With URP, set **MSAA to 4x** there by hand.

---

## Unity 6 update

Other settings Unity recommends for Quest with URP:

| Setting | Where | Value |
|---|---|---|
| Graphics API | Player › Other Settings | **Vulkan** |
| HDR | URP Asset | **Off** |
| Terrain Holes | URP Asset | **Off** |
| Post-processing | Universal Renderer Data | **Off**, unless you really need it |
| MSAA | URP Asset | **4x** |

**Sources:** [Meta – Prepare your app for publishing](https://developers.meta.com/horizon/documentation/unity/unity-prepare-for-publish/) · [Unity – Meta Quest build profile](https://docs.unity3d.com/Manual/xr-meta-quest-build-profile-settings.html) · [Unity OpenXR: Meta – graphics settings](https://docs.unity3d.com/Packages/com.unity.xr.meta-openxr@2.5/manual/get-started/graphics-settings.html)

## Checklist

- [ ] Android module installed, platform switched (Meta Quest build profile in Unity 6)
- [ ] ASTC texture compression
- [ ] Linear colour space, Vulkan
- [ ] Multithreaded rendering, static and dynamic batching on
- [ ] Minimum API 29 or higher, target automatic
- [ ] IL2CPP + ARM64, install location automatic
- [ ] Multiview / single-pass stereo rendering
- [ ] Quest quality level: 1 pixel light, 4x MSAA, hard or baked shadows, no soft particles

## Resources

[Unity Game Settings for the Meta Quest](https://www.youtube.com/watch?v=swQFRKlgL24)<BR>
[Optimize VR Settings](https://www.youtube.com/watch?v=BeB9Cx_msKA)