# Genesis Pro for MicroVerse

Genesis Pro is an editor toolkit that builds MicroVerse terrains **from your own assets**: you drag terrain layers and prefabs onto ready-made templates, and it creates the MicroVerse stamps for you. Everything it makes is normal, non-destructive MicroVerse data, so you can still edit every stamp by hand.

> Genesis (the older tool) worked *top-down*: you described terrain features and it built the world. Genesis Pro works *bottom-up*: you start from the textures, plants and objects you want.

**Needs:** MicroVerse (Core Collection) and some content: terrain layers, grass, tree and rock prefabs (e.g. a NatureManufacture environment).
[Asset Store](https://assetstore.unity.com/packages/tools/terrain/genesis-pro-for-microverse-384942)

---

## 1. Prepare the scene

1. Make a new scene. Remove the default geometry (and fog or global volume if they get in the way).
2. Add a **MicroVerse terrain**.
3. From the MicroVerse **Content Browser**, add a **height map stamp** and adjust its height.
4. Raise the **Shadow Distance** on the render pipeline asset (e.g. 300) so distant trees keep their shadows (optional)

## 2. Open Genesis Pro

- **Window → Genesis Pro**, then open **Quick Launch**: every tool is one click away.
- Panels can be docked in the editor or moved to a second screen. You can hide their headers.
- Click **?** on a panel for help and its keyboard shortcuts.

## 3. Paint the ground — Stamp Creator

The **Stamp Creator** has drop pads (templates). Drop an asset on a pad and a ready-configured stamp is created.

1. Open the asset gallery and filter on **terrain layers**.
2. Drag a terrain layer onto **Single Texture** → a texture stamp is created.
3. Adjust it: make it **global** (Global / Fall-off / Center / Fit / Scale buttons), change the range, the layer weight, or add flow.
4. To put **several layers in the same stamp**, hold **Shift** while dropping until the pad shows it will be added, then release. Rename the stamp (e.g. *Ground*).

## 4. Place textures by terrain shape — Filter Presets

1. Select a texture stamp.
2. Open **Filter Presets**. It previews each preset on your terrain.
3. Click a preset to apply its filter to the stamp, for example:
   - **Slopes**: *Gentle slopes*, *Slopes only*
   - **Curvature**: *Strong hollows*, *Ridges and hollows strict*
   - **Flow**: *Flow lines only*
4. **None** removes the filter. Fine-tune the curves afterwards for your terrain.
5. The order of texture stamps matters: drag a stamp **higher in the hierarchy** to paint it on top (e.g. sand above gravel).

> Make sure the stamp you want is selected, not its parent: some panels select the parent by default.

## 5. Add vegetation and objects

Drag prefabs onto the matching pads in the **Stamp Creator**:

| Content | Drop on |
|---|---|
| Grass, small plants | **Dense Grass** (detail stamp) |
| Flowers | **Flower Fields** |
| Trees | **Medium Forest**, **Light Forest** (tree stamps) |
| Rocks, props | **Sparse Rocks** (object stamp) |

Each pad uses a template preset, so the stamp comes with sensible settings. You can create your own templates and collections.

## 6. Adjust many stamps at once — Variator & Noise Presets

- **Variator:** select one stamp, or a **parent** to affect all its children. Move the **density** slider, or re-roll seeds and noise offsets for variation.
  *Keep grass density low for VR performance.*
- **Noise Presets:** select a stamp or parent and click a noise preset to break up patterns (e.g. patchy flower fields). You can add your own presets.

## 7. Keep plants off the wrong ground — Distribution

Use **Distribution** to limit vegetation to certain terrain layers (e.g. no grass on sand or gravel):

1. Select the vegetation stamps (grass, flowers, trees).
2. Either click **Picking** and then click on the terrain, or choose from the **list of terrain layers** on the terrain.
3. **Click** sets the layer, **Shift-click** adds a layer and **Ctrl-click** removes one. Then **Apply**.

The stamps get a texture filter, so they only grow on the chosen layers.

## 8. Save your work as a reusable biome

1. Switch to **Restructure** mode and select the stamps that make up the look (textures, grass, flowers, forests, rocks).
2. Click **Reparent and Convert** and name the biome (e.g. *Meadow Biome*). Genesis Pro groups the stamps, resets the fall-off overrides and adds a clear stamp, making it a proper biome.
3. Drag it into a collection and **create a thumbnail**. It can now be placed in other scenes.

## 9. Useful extras

- **Ambient presets:** drag one into the scene to change the lighting mood quickly.
- **Stamp Picker:** click a point on the terrain to see which height, texture, detail and tree stamps contribute there. It's an estimate, but handy for finding "which stamp made this?".
- **World Wizard:** one click creates a randomly populated terrain. It's a quick starting point you can then refine with the tools above.
- **Ctrl+Z / Ctrl+Y** undo and redo.

---

**Sources:** Roland C (Rowlan) on YouTube: [World Wizard](https://www.youtube.com/watch?v=ti_ute5vCTI) · [Genesis Pro – A New Release Introduction](https://www.youtube.com/watch?v=y4o_3-4Ylw4) · [Update September 2026](https://www.youtube.com/watch?v=Ts0wYdK97qM)
