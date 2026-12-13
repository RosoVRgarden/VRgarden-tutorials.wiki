# Making a MetaHuman in Unreal Engine 5.6+ then export it to Unity 6.3+

A step-by-step guide to making a MetaHuman character directly inside Unreal Engine 5.6, from turning on the plugins to placing the finished character in a level. It also covers errors you are likely to hit along the way. At the end, I explain how to export then import the Metahumans in Unty. 

Based on the video [Easy Way How to Import MetaHuman into Unreal Engine 5.6](https://www.youtube.com/watch?v=x-q73Yw_Tgc) by EZ Unreal (June 2025, about 4 minutes). The steps below are a summary in my own words.

---

## What you need

- Unreal Engine 5.6+ installed through the Epic Games Launcher.
- An Epic Games account, used to sign in to metahuman.com.

---

## 1. Download the MetaHuman core data (0:16)

1. In the Epic Games Launcher, open **Unreal Engine > Library**.
2. Next to your 5.6 install, open the **drop-down menu** (the small arrow by Launch) and choose **Options**.
3. Scroll down, tick **MetaHuman Creator Core Data** and click **Apply**.
4. Wait while it initialises and downloads, then **Launch** the engine.

## 2. Enable the MetaHuman Creator plugin (0:38)

1. Open your project, then **Edit > Plugins**.
2. Search for **metahuman** and tick **MetaHuman Creator**.
3. Accept the warning that the plugin is in beta, then click **Restart Now**.

## 3. Create a MetaHuman character asset (0:56)

1. In the **Content Browser**, right-click and choose **MetaHuman > MetaHuman Character**.
2. Give it a name.
3. Double-click the new asset to open it.

### Fix: "Missing project settings" (1:09)

The first time you open it, a message says some project settings are missing.

1. Click **Enable Missing**.
2. Accept the restart.
3. After the restart, create the character asset again (step 3) and open it.

## 4. Shape the character

- Dock the MetaHuman editor window where it suits you.
- Use the Body panel on the left to adjust the figure.
- Under Hair and Clothing, add a hairstyle and default garments.

## 5. Download textures and rig the character

### Fix: texture download error (1:53)

Clicking **Download textures** can fail with an error. To fix it:

1. Go to **metahuman.com** and **sign in with your Epic Games account**, completing two-factor sign-in if asked.
2. Back in Unreal, click **Create Full Rig**.
3. Accept the face-mesh agreement and click **Confirm**. Unreal now auto-rigs the face.
4. Click **Download Texture Source** again. It should now work.

### Editing after rigging

- While the rig is in place, the character can't be edited. Click **Remove Rig** if you want to change it, then download the textures and **Create Full Rig** again.
- Turn on **playback** and press play to preview the rigged MetaHuman in a pose.

## 6. Assemble the MetaHuman (3:38)

1. Open the **Assembly** section.
2. Click **Assemble**. Unreal builds a ready-to-use Blueprint for the character.

Issue: sometimes you need to go back to the level and open Metahuman again in order to see the Assemble function.

## 7. Put the Metahuman in a level (4:04)

1. Open a level, for example the **First Person** template.
2. In the Content Browser, open the **MetaHumans** folder and find your character's Blueprint (named **BP_** followed by the character name).
3. Drag it into the level.
4. Press **Play** (F11 for full screen). The first time, wait a moment while the shaders compile.

## 8. Export the Metahuman

There are many ways to export a metahuman but none are yet compatible with Unity. At the moment, I have tried [GoDNA Character Export Utility] (https://www.fab.com/listings/ca55a2e2-9054-4d81-a897-3b47775d1690) and [Blender importer by Digiform] (https://www.youtube.com/watch?v=Bp9egnPTGrw).

1. With GoDNA Character Export Utility, the easiest is to install it directly in the the [Fab store](https://www.fab.com/listings/ca55a2e2-9054-4d81-a897-3b47775d1690)
2. To export, go to Tools > GoDNA > Export Selected MetaHuman Blueprint (or right-click the Blueprint).
3. When it finishes the export, you get a message asking to open it in Godot but we will open it in Unity instead. 
4. Go to the explorer / finder and go to Unreal Projects folder > {your project} > Saved > GoDNAHumanExporter. Eventual warnings and errors are explained in the folder meshes/ export_log.txt. 
5. Move the GoDNAHumanExporter folder containing the files (for example `one.gdna`, `meshes/`, `textures/`) into an easier place to find. 

## 9. Import Metahuman in Unity

The project is in testing, be warned that there might be issues with the character, the dress or the animation.

1. Import using the Tools > Metahuman Import tool. 
2. Create a timeline, import animations, place the character like in the Character Controler importer. 

---

## Quick troubleshooting

| Problem | Fix |
|---|---|
| "Missing project settings" when opening the character | Click **Enable Missing**, restart, reopen |
| Texture download fails | Sign in at metahuman.com with your Epic account, then **Create Full Rig** and download again |
| Can't edit the character | **Remove Rig**, edit, then rig again |
| Character looks grey or unfinished in Play | Wait for shaders to finish compiling |
