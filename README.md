# Polygon Sci-Fi Frontier — Asset Regeneration Catalog

An unofficial reference catalog for the 33 images on the Synty Store page for **POLYGON Sci-Fi Frontier**. It gives long regeneration prompts for each full plate and for 627 individual asset targets. Plates and the v1.0/v1.1 assets are observed in the gallery images; the 400 assets added in v1.2 are extrapolations beyond those 33 plates.

Original art belongs to Synty Studios. This catalog is a fan reference only. The prompts help you approximate the look; they do not copy the original assets.

**Plate art is links only.** This public copy does not include the 33 plate JPGs. The 33 JPGs were removed on 30 Dec 2026 until Synty Studios agrees. They are saved in the separate **MECHA-PLANNING** project (local only). The viewer and `CATALOG.md` link to the original images on the Synty Store CDN.

## Open the catalog

1. Extract this folder to `D:\sci-fi-frontier-catalog` (or any folder you like).
2. Double-click `index.html`.
   - It opens in your browser directly from the folder. No server is needed.
   - Prompts work offline. Plate images load from links to the Synty Store CDN, so images need internet. Web fonts are optional and fall back to system fonts.
3. For a plain text version, open `CATALOG.md`.

## Folder contents

| Path | What it is |
| --- | --- |
| `index.html`, `styles.css`, `app.js` | The static catalog viewer. |
| `CATALOG.md` | Full Markdown catalog with prompts, palettes, avoid lists and tags. |
| `data/catalog.json` | Full catalog data for tools and scripts. |
| `data/catalog.js` | Same data, preloaded so `index.html` works from `file://`. |
| `data/parts/*.json` | Source entries. Edit these, then rebuild. |
| `files/sci-fi-frontier-catalog.zip` | Public ZIP package without the 33 plate JPGs. |
| `scripts/build_catalog.mjs` | Merge, validate and export script. Needs Node.js. |
| [Reference plates](#reference-plates-links-only) | Links to the 33 original plates on the Synty Store CDN. No local copies. |

## Counts

- 33 plates (scene renders, character posters, decal sheet, vehicle sheet, building sheets, environment sheet, prop sheet)
- 627 individual asset targets
- 660 total catalog entries
- 8 categories: scenes, characters, vehicles, weapons, buildings, environment, props, decals

## Reference plates (links only)

Source gallery: https://syntystore.com/products/polygon-sci-fi-frontier

| ID | Plate | Original image link |
| --- | --- | --- |
| P01 | Pack Icon — Mechanic & A-Frame Pod | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SyntyStore_Icon_POLYGON_SciFiHorror.png) |
| P02 | Outback Homestead | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Outback_01_01.png) |
| P03 | Farm Work Crew | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Farm_01_01.png) |
| P04 | Harvester & Alien Cook | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Harvester_01_01.png) |
| P05 | Grub Hub at Sunrise | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Grub_Hub_01_01.png) |
| P06 | Mechanic's Garage | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Mechanic_01_01.png) |
| P07 | Logistics Pad | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Pad_01_01.png) |
| P08 | Cantina Crowd | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Bar_01_01.png) |
| P09 | Cantina Booth Game | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Bar_Booth_01_01.png) |
| P10 | Crime Boss Booth | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Bar_Boss_01_01.png) |
| P11 | Town at Sunset | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Town_Sunset_01_01.png) |
| P12 | Canyon Chase | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Chase_01_01.png) |
| P13 | Farmlife from Above | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Farmlife_01_01.png) |
| P14 | Ravine Pass | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Ravine_01_01.png) |
| P15 | Market Street — Day | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Market_01_01.png) |
| P16 | Market Street — Night | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Market_02_Night_01.png) |
| P17 | Drop Pod Landing | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_DropPod_01_01.png) |
| P18 | Camp Gathering | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Camp_Gathering_01_01.png) |
| P19 | Jungle Convoy | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Jungle_01_01.png) |
| P20 | Moist Outpost Patrol | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Moist_01_01.png) |
| P21 | Life Moving | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_LifeMoving_01_01.png) |
| P22 | Alien Artifact Dig | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/SS_Alien_Artifact_01_01.png) |
| P23 | Cast Poster — Law & Disorder | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layout_Characters_02_03.png) |
| P24 | Cast Poster — Arms & Outlaws | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layout_Characters_02_01.png) |
| P25 | Cast Poster — Frontier Crew | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layout_Characters_02_02.png) |
| P26 | Decals, Posters & Glyph Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layouts_Decals_01_01.png) |
| P27 | Vehicles & Attachments Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layout_Vehicles_01.png) |
| P28 | Weapons & Tools Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layout_Weapons_01.png) |
| P29 | Towers & Habitats Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layouts_Buildings_01_01.png) |
| P30 | Modular Kit & Saloon Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layouts_Buildings_02_01.png) |
| P31 | Environment & Flora Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layouts_Environment_01_01.png) |
| P32 | Tech, Signs & Large Props Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layouts_Props_01_01.png) |
| P33 | Small Props & Set Dressing Sheet | [original image](https://cdn.shopify.com/s/files/1/2231/6843/files/Layouts_Props_02_01.png) |

The original 2560 px JPG copies are not in this public copy. They live in the separate local **MECHA-PLANNING** project until Synty Studios agrees. Do not redistribute them.

## Rebuild (optional)

If you edit a file in `data/parts/`, run this from the project folder:

```bash
node scripts/build_catalog.mjs
```

The script checks the JSON, writes `data/catalog.json`, `data/catalog.js` and `CATALOG.md`. Then reload `index.html` in your browser.

## Notes

- `index.html` uses `data/catalog.js` when present. If you delete that file, the page fetches `data/catalog.json` instead, which needs a local web server.
- To start a local server instead: `python -m http.server 8000`, then open `http://localhost:8000/`.
- The 33 plate JPGs are not in the public site, the ZIP or this folder. Only the links above remain.
