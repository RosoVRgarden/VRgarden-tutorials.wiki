Rendering & Geometry: Use batching (static/dynamic) to reduce draw calls. Implement LOD to reduce poly counts for distant objects. Avoid complex shaders; use simple, optimized mobile shaders.

Textures & Lighting: Keep textures compressed (ASTC). Use baked lighting instead of real-time lights where possible.

Performance Tools: Actively use the Oculus Debug Tool to analyze performance, monitoring GPU/CPU bottlenecks.

Mobile-Specific Settings: Utilize Fixed Foveated Rendering to lower resolution at the edges of the screen.

Unity/Unreal Setup: Set up your project in Unity or Unreal for Android. Use the Meta Quest Runtime Optimizer to improve performance.

[Unity Game Settings for the Meta Quest](https://www.youtube.com/watch?v=swQFRKlgL24)<BR>
[Optimize VR Settings](https://www.youtube.com/watch?v=BeB9Cx_msKA)