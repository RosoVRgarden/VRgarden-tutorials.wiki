# Making dresses for Character Creator / MetaHuman

## The two halves of the job

1. **Making** the dress (design tool: Marvelous Designer, CLO, Blender, Style3D…)
2. **Putting it on** the character (CC4, MetaTailor, MetaHuman outfit pipeline)

>> Most of the difficulty is in step 2, especially for MetaHuman.

## Recommendation

- **Baseline (everyone):** CC4 + dress packs that include *cloth bases*, 
It can be restyled with the [Substance Appearance Editor](https://www.youtube.com/watch?v=L-eBm4VW7qU). Quick, no modelling.
- **Market Place:** Buy a dress on the [Reallusion market place](https://marketplace.reallusion.com).
- ** MetaTailor:** has a vast library of ready made dresses. Free to export 5 fbx per month or pay for a month of services.
- **Make your own dress:** Marvelous Designer student plan (Mac or PC), start from a sample garment, bring it back into CC4 or Metahuman.


## Comparison

| Tool | Platform | Education price | Ready examples | Difficulty |
|---|---|---|---|---|
| Marvelous Designer | Win + Mac (Apple Silicon) | Student $8.25/month (4-year eligibility); school: $300/seat/yr, $150 for 10+ seats; 2-week trial | Sample garments to adapt | Medium |
| CLO | Win + Mac | Student $25/month or $225/year (50% off); 14-day trial — verify student status *before* the trial | Few built in (tee only); more on CONNECT marketplace | Medium; fashion/manufacturing focus |
| MetaTailor | **Windows only** | Free (5 FBX exports/month); Pro $35/month or $336/year; no edu discount found | Library (free + Pro + partner + Daz Originals) — dress content not confirmed | Easy (fitting only, not designing) |
| Character Creator 4/5 | **Windows only** | Already own CC4; 60% edu coupon from Reallusion | Built-in templates limited; buy packs | Very easy |
| MetaHuman Creator (Unreal) | Win, Mac & Linux from UE 5.7 | Free | Outfits on Fab | Hard (Dataflow / Chaos Cloth setup) |
| Blender + Simply Cloth Studio | Win + Mac + Linux | Free Blender; add-on $36, or $66 with 200+ garment patterns | Pattern library (with $66 version) | Hard |
| Blender + Garment Tool / Garment Studio (beta) | Win + Mac + Linux | Paid add-ons | Few samples | Hard |
| Style3D Studio | Win + Mac | 30-day trial; student offers unconfirmed | Yes | Medium; fashion oriented |

## Notes per tool

### Marvelous Designer (main pick)
- Same simulation engine as CLO but aimed at games/film, and about a third of CLO's student price.
- MD 2025.2 imports a MetaHuman (DNA) as avatar; exports USD for Unreal. Requires UE 5.6+ (UE 5.5 not compatible for cloth assets).
- Epic's sweater tutorial starts from an MD sample garment and edits pattern pieces — a good model for non-fashion students.

### CLO
- Use only if pattern accuracy / fashion realism is the goal. Otherwise MD is better value for game characters.

### MetaTailor
- Auto-fits and skin-weights existing garments to any biped avatar (CC4, MetaHuman, Unity…).
- Bridge plugins (one-click CC4 / Unreal / Unity round trip) require Pro. Free tier = manual FBX export/import.
- Version 3.0 (30 Nov 2026) rebuilt the marketplace. **To check:** open a free account and browse the library to judge the realism of the dresses before paying.
- Can also fit garments bought elsewhere or made in MD (check store licences for use outside their own software).

### Character Creator 4 — dress packs with editable bases
- Shirt Style Dresses: 2 cloth bases + 10 pre-textured dresses
- Summer Dresses: cloth bases + textured pieces, Substance-editable
- Sckript Women Collection 4.0: 8 looks, 22 clothing items
- Sckript Dickens Women Collection (1812–1864): ~$52.50 on sale, needs CC 4.10+
- Check whether the 60% edu coupon applies to Content Store packs.
- Reallusion "Street Fashion – Marvelous Designer Pipeline Learning Resources": PDF + 6 videos + 7 wind coats (970 MB). Price not shown; uses ZBrush + Maya, so probably too advanced/dated for students — useful as teacher reference only.

### MetaHuman native outfit pipeline
- Official MD → MetaHuman guide: **8 steps, ~35 sub-steps**, using the experimental Dataflow Editor. Too technical for this group.

## Difficulty (main stages; counts marked * are estimates from tutorials)

| Route | Stages | Difficulty |
|---|---|---|
| CC4 + bought dress with cloth bases | Apply, then restyle | Very easy |
| Garment → MetaTailor → CC4 / MetaHuman | ~5* | Easy |
| Marvelous Designer → CC4 | ~6–8* | Medium |
| Marvelous Designer → MetaHuman (resizable outfit) | 8 steps / ~35 sub-steps (official guide) | Hard |
| Blender + add-on → CC4 / MetaHuman | ~8–10* | Hard |

## Links

- Marvelous Designer student plan: https://support.marvelousdesigner.com/hc/en-us/articles/59985521768345
- Marvelous Designer academic (school) licence: https://support.marvelousdesigner.com/hc/en-us/articles/47358257905049
- MD → MetaHuman USD workflow: https://support.marvelousdesigner.com/hc/en-us/articles/52699135975705
- Epic — CLO / MD to MetaHuman resources: https://www.unrealengine.com/news/tailoring-for-metahumans-clo-and-marvelous-designer-to-unreal-engine-demo
- CLO pricing: https://support.clo3d.com/hc/en-us/articles/115012815487
- MetaTailor pricing: https://metatailor.com/pricing
- Reallusion education licensing: https://www.reallusion.com/global-training/educational-licensing.html
- Reallusion Street Fashion MD pack: https://www.reallusion.com/ContentStore/Character-Creator/Pack/MDCG-Street-Fashion-Learning-Resource/default.html
- Simply Cloth Studio: https://superhivemarket.com/products/simply-cloth
- Garment Tool: https://bartoszstyperek.gumroad.com/l/GarmentTool
