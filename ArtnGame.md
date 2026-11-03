Sky Master ULTIMATE URP Beta 32 is a standalone project, so should remove anything installed from store.

Then install the "Sky Master ULTIMATE URP Beta 32 - Unity 6000.5.7" package.

I have added prefabs in the PREFABS -> URP folder for direct use and a ARTnGAME Menu with prefabs, the A6 and A7 need an existing camera in the scene.

Prefabs presentation playlist for reference:
https://www.youtube.com/watch?v=e0OW_gE_ef8&list=PLJQvoQM6t9Gfcr7Lm1eAzJETknCsQsgHY&pp=gAQB

There is also a sample pipeline for direct use with the SKY MASTER URP in its name, where can also see
the setup of the forward renderer features, which is mainly the feature for each effect and a material
referenced in its Material slot that renders the effect. The rest of variables are controlled by the
connect scripts on camera.

To use the Vehicle demo with snow tracks in scene "Demo Volumetric Lighting Sky Master URP 5a", must first add a layer named "Ground". Then add in the input list the following:
"LeftStickJoystick1", "LeftTriggerJoystick1", "RightTriggerJoystick1", "YButtonJoystick1" and "AButtonJoystick1".

The setup for each axis is shown in the following images
https://www.imgur.com/Lh28BTF.jpg
https://www.imgur.com/9eDZv4Y.jpg
https://www.imgur.com/LFGvp6r.jpg

Video tutorials playlists:
https://www.youtube.com/watch?v=vJIka5aX94o&list=PLJQvoQM6t9GdvknDg470wVngbVAo_WEGo&index=1
https://www.youtube.com/watch?v=w6useVWMeMM&list=PLJQvoQM6t9Gead80gg5MSyN-gsEzmO0LW&index=1

Prefab A8 use with effect controllers decoupled from the main camera (Still need a camera tagged as MainCamera in scene prior to use)
https://youtu.be/BkTOzvA3B8A

Volume noise in fog video (1.1.2)
https://www.youtube.com/watch?v=LXJl2797RoI

Per light control Video (v1.1.3)
https://www.youtube.com/watch?v=3s4O5pnOjrU

The A6 and A7 prefabs are auto configured on the camera, can drag in the scene directly and then tweak. Can also use the sample pipeline and renderers to avoid doing any setup on the renderer side. Note that the 2ond renderer is used for water reflections (so clouds are configured as for reflections in the renderer).

Also there is a EMPTY renderer without any image effects, this is used for the Depth renderer which should not have any image effects and is also best practice to set it as Default renderer so the scene view uses an image effects free renderer.

All systems are optional and can use as needed.

Besides the default Shuriken particles, have also a Vertex based very fast system for Rain and Snow as well as a VFX rain effect that is also affected by local lights.

Getting started:
First setup the "SKY MASTER 6000" named included sample pipeline in both Graphics and Quality settings pipeline asset slots. Then in a scene with camera can use the A6 or A7 prefabs in Windows -> ARTnGAME panel to get started. The other prefabs have their own camera, so can instantiate them in scene and disable their camera 
and copy the effects from it to other cameras or use it directly. The Decoupled A8 prefab uses an object tagged as "SkyMasterEffects" to put all effect controllers, so is decoupled from
the main camera. Make sure to have a camera tagged as "MainCamera" in the scene before inserting it from the prefabs panel.

The effects controllers like connect Fog or connect clouds must be either on the camera tagged as MainCamera in scene or in an object with tag "SkyMasterEffects". 
It is highly recommended to use DX11 or Vulkan, as DX12 is very unstable in Unity 6.4 and above and much slower also than DX11.