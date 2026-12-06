# VRgarden Tools

Throughout the years, I have been developing a series of **Tools** to help students with their work. Handmade first, they are now all made using Claude. They are located in the tools menu and grouped by the following categories: animation, material, performance and utils. 

<p align="left"><img src="images/tools.jpg" width=70%></p>

## Animation

- **Animation Browser:** use it when you're building a Timeline and need to find an animation to try. It lists all the clips in a folder do you can easily drag a clip straight onto a Timeline animation track.
- **Timeline Clip Offset Tool:** use it when a character's animation plays in the wrong place or facing the wrong way on the Timeline. Shift+click where they should stand, and new clips you drop on that character's track are placed there too.
- **Attach Prop to Hand:** use it when a character's animation shows them holding something, like a knife for cooking or a bottle for pouring. The prop follows the hand and only appears while that clip plays.
- **Fix Animation:** use it when an animation doesn't play at all on your character, typically clips made for an Unreal / Maximo skeleton. It re-imports them as Humanoid so they play on any Humanoid character; you can fix one file or a whole folder.
- **Timeline Trigger Zone:** simplifies the creation of a trigger zone where the VR user enters and triggers timeline animation or any types of animations.
- **Walk Path:**: simplifies the process of making a character walking by following a spline. It also detects objects in the way and stops when it bumps into something.

## Material

- **Lightmap Model Check:** use it right after importing an FBX model that will get baked lighting. It checks the model's lightmap UVs, static settings and materials, and tells you what to fix before you bake.
- **Material Importer (Quixel Fab):** use it to turn a downloaded texture set (Megascans or Poliigon) into a ready-to-use URP material. It finds each map by its name, packs them the way Unity needs and sets the import settings.
- **Texel Density Checker:** use it when some models look sharper or blurrier than others. It measures and evens out texture resolution, so every surface has the same detail.
- **Texture & Material Flip:** use it when a texture is upside down, mirrored or turned the wrong way on a model. It flips or rotates the texture or a whole material, with a preview before you apply.

## Performance

- **Optimiser:** use it when the VR scene stutters, or before adding many models. It measures triangles, draw calls, shadows and texture memory, and shows which models need LODs.

## Utils (maintenance tools)

- **Export New Version as Package:** packs every updates since a specific day, without the scenes, so I can easily update your projects without deleting anything. 
- **URP White Light Fixer:** use it when white blobs or glows appear in the scene only from certain camera angles. It checks the URP settings known to cause this, with one-click fixes that you can undo. 
