# Making a MetaHuman in Unreal Engine 5.6+ and exporting it to Unity 6.3+

A step-by-step guide to making a MetaHuman character directly inside Unreal Engine 5.6, from turning on the plugins to placing the finished character in a level. It also covers errors you are likely to hit along the way. At the end, I explain how to export the MetaHuman and import it into Unity.

Based on the video [Easy Way How to Import MetaHuman into Unreal Engine 5.6](https://www.youtube.com/watch?v=x-q73Yw_Tgc) (EZ Unreal, June 2025) and Anderson Rohr's [Quick Tutorial](https://www.youtube.com/watch?v=z_tEoNW9PKI) (2025)

---

## What you need

- Unreal Engine 5.6+ installed through the Epic Games Launcher.
- An Epic Games account, used to sign in to metahuman.com.

---

## 1. Download the MetaHuman core data

1. In the Epic Games Launcher, open **Unreal Engine > Library**.
2. Next to your 5.6 install, open the **drop-down menu** (the three dots) and choose **Manage modules and plugins**.
3. Tick **MetaHuman Creator Core Data** and click **Apply**.
4. Wait while it initialises and downloads, then **Launch** the engine.

<p align="left"><img src="images/metahuman.jpg" width=70%></p>

## 2. Enable the MetaHuman Creator plugin

1. Open your project, then **Edit > Plugins**.

<p align="left"><img src="images/metahuman0.jpg" width=60%></p>

2. Search for **Metahuman** and tick **MetaHuman Creator** (also check [Metahuman plugins](https://dev.epicgames.com/documentation/metahuman/metahuman-plugins-overview-in-unreal-engine) if you want to know more)

<p align="left"><img src="images/metahuman1.jpg" width=85%></p>

3. Accept the warning that the plugin is in beta, then click **Restart Now**.

## 3. Create a MetaHuman character asset

1. In the **Content Browser**, right-click and choose **MetaHuman > MetaHuman Character**.
2. Give it a name.
3. Double-click the new asset to open it.

<p align="left"><img src="images/metahuman3.jpg" width=50%></p>

### Fix: "Missing project settings"

The first time you open it, a message says some project settings are missing.

1. Click **Enable Missing**.
2. Accept the restart.
3. After the restart, create the character asset again (step 3) and open it (double click)

<p align="left"><img src="images/metahuman4.jpg" width=100%></p>

## 4. Shape the character

- Dock the MetaHuman editor window where it suits you.
- Use the Body panel on the left to adjust the figure.
- Under Hair and Clothing, add a hairstyle and default garments.

<p align="left"><img src="images/metahuman5.jpg" width=75%></p>

## 5. Download textures and rig the character

### Fix: texture download error

Clicking **Download textures** can fail with an error. To fix it: go to **metahuman.com** and **sign in with your Epic Games account**, completing two-factor sign-in if asked.

1. Back in Metahuman, click **Create Full Rig**.
2. Accept the face-mesh agreement and click **Confirm**. Unreal now auto-rigs the face.
3. Click **Download Texture Source** again. It should now work.
4. Turn on **playback** and press play to preview the rigged MetaHuman in a pose.

### Editing after rigging

**Note:** while the rig is in place, the character can't be edited. Click **Remove Rig** if you want to change it, then download the textures and **Create Full Rig** again.

<p align="left"><img src="images/metahuman6.jpg" width=100%></p>

## 6. Assemble the MetaHuman

1. Open the **Assembly** section (left)
2. Choose UE Optimised with a High quality (UE Cinematic is too heavy and doesn't work with well with the exporter)
2. Click **Assemble**. Unreal builds a ready-to-use Blueprint for the character.

**Issue:** sometimes you need to go back to the level and open the MetaHuman again to see the **Assemble** button.

## 7. Put the MetaHuman in a level

1. Open a level, for example the **First Person** template.
2. In the Content Browser, open the **MetaHumans** folder and find your character's Blueprint (named **BP_** followed by the character name).
3. Drag it into the level.
4. Press **Play** (F11 for full screen). The first time, wait a moment while the shaders compile.

## 8. Export the MetaHuman

There are many ways to export a MetaHuman, but none of them works with Unity yet. So far, I have tried the [GoDNA Character Export Utility](https://www.fab.com/listings/ca55a2e2-9054-4d81-a897-3b47775d1690) and the [Blender importer by Digiform](https://www.youtube.com/watch?v=Bp9egnPTGrw).

1. The easiest way to install the GoDNA Character Export Utility is directly from the [Fab store](https://www.fab.com/listings/ca55a2e2-9054-4d81-a897-3b47775d1690).
2. To export, go to **Tools > GoDNA > Export Selected MetaHuman Blueprint** (or right-click the Blueprint).
3. When the export is finished, a message asks whether to open it in Godot. Skip this: we will open it in Unity instead.
4. In File Explorer (Windows) or Finder (Mac), go to **Unreal Projects > {your project} > Saved > GoDNAHumanExporter**. Any warnings and errors are listed in `meshes/export_log.txt`.
5. Move the GoDNAHumanExporter folder with its files (for example `one.gdna`, `meshes/`, `textures/`) somewhere easier to find.

## 9. Import the MetaHuman into Unity

The importer is still being tested, so there may be issues with the character, the clothes or the animation.

1. Import it with **Tools > MetaHuman Import**.
2. Create a Timeline, import the animations and place the character, as with the Character Controller importer.

---

## Quick troubleshooting

| Problem | Fix |
|---|---|
| "Missing project settings" when opening the character | Click **Enable Missing**, restart, reopen |
| Texture download fails | Sign in at metahuman.com with your Epic account, then **Create Full Rig** and download again |
| Can't edit the character | **Remove Rig**, edit, then rig again |
| Character looks grey or unfinished in Play | Wait for shaders to finish compiling |

## Ressources

[Metahuman-documentation](https://dev.epicgames.com/documentation/metahuman/metahuman-documentation)<br>
[Tailoring-your-own-wardrobe-items](https://dev.epicgames.com/documentation/metahuman/tailoring-your-own-wardrobe-items)<br>
[Metahuman Fab store](https://www.fab.com/channels/metahuman)<br>
[Metahuman vs Character Creator](https://www.youtube.com/watch?v=ceNsJupyD5k)
