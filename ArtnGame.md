Sky Master ULTIMATE URP Beta 32 is a standalone project, so you should remove anything installed from the Asset Store.

Then install the "Sky Master ULTIMATE URP Beta 32 - Unity 6000.5.7" package.

I have added prefabs in the PREFABS -> URP folder for direct use, and an ARTnGAME menu with prefabs; the A6 and A7 prefabs need an existing camera in the scene.

Prefabs presentation playlist for reference:
https://www.youtube.com/watch?v=e0OW_gE_ef8&list=PLJQvoQM6t9Gfcr7Lm1eAzJETknCsQsgHY&pp=gAQB

There is also a sample pipeline for direct use with SKY MASTER URP in its name, where you can also see
the setup of the forward renderer features, which is mainly the feature for each effect and a material
referenced in its Material slot that renders the effect. The rest of the variables are controlled by the
connect scripts on the camera.

To use the Vehicle demo with snow tracks in scene "Demo Volumetric Lighting Sky Master URP 5a", you must first add a layer named "Ground". Then add in the input list the following:
"LeftStickJoystick1", "LeftTriggerJoystick1", "RightTriggerJoystick1", "YButtonJoystick1" and "AButtonJoystick1".

The setup for each axis is shown in the following images:
https://www.imgur.com/Lh28BTF.jpg
https://www.imgur.com/9eDZv4Y.jpg
https://www.imgur.com/LFGvp6r.jpg

Video tutorials playlists:
https://www.youtube.com/watch?v=vJIka5aX94o&list=PLJQvoQM6t9GdvknDg470wVngbVAo_WEGo&index=1
https://www.youtube.com/watch?v=w6useVWMeMM&list=PLJQvoQM6t9Gead80gg5MSyN-gsEzmO0LW&index=1

Prefab A8, with effect controllers decoupled from the main camera (it still needs a camera tagged as MainCamera in the scene before use):
https://youtu.be/BkTOzvA3B8A

Volume noise in fog video (1.1.2)
https://www.youtube.com/watch?v=LXJl2797RoI

Per light control Video (v1.1.3)
https://www.youtube.com/watch?v=3s4O5pnOjrU

The A6 and A7 prefabs are auto-configured on the camera; you can drag them into the scene directly and then tweak them. You can also use the sample pipeline and renderers to avoid doing any setup on the renderer side. Note that the second renderer is used for water reflections (so clouds are configured as for reflections in the renderer).

There is also an EMPTY renderer without any image effects. It is used for the Depth renderer, which should not have any image effects, and it is also best practice to set it as the Default renderer so that the scene view uses a renderer free of image effects.

All systems are optional and can be used as needed.

Besides the default Shuriken particles, there is also a very fast vertex-based system for Rain and Snow as well as a VFX rain effect that is also affected by local lights.

Getting started:
First, set up the included sample pipeline named "SKY MASTER 6000" in the pipeline asset slots of both the Graphics and Quality settings. Then, in a scene with a camera, you can use the A6 or A7 prefabs in the Windows -> ARTnGAME panel to get started. The other prefabs have their own camera, so you can instantiate them in the scene and either disable their camera 
and copy the effects from it to other cameras or use it directly. The Decoupled A8 prefab uses an object tagged as "SkyMasterEffects" to hold all the effect controllers, so it is decoupled from
the main camera. Make sure to have a camera tagged as "MainCamera" in the scene before inserting it from the prefabs panel.

The effect controllers, such as connect Fog or connect clouds, must be either on the camera tagged as MainCamera in the scene or on an object with the tag "SkyMasterEffects". 
It is highly recommended to use DX11 or Vulkan, as DX12 is very unstable in Unity 6.4 and above and also much slower than DX11.