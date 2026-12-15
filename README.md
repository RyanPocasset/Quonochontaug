# Quonochontaug Pond: water, algae, depth and shoreline

**Live map: https://ryanpocasset.github.io/Quonochontaug/**

An interactive map and analysis of Quonochontaug Pond, a 769-acre coastal salt pond in Westerly and Charlestown, Rhode Island. It covers water testing from 2006 to 2024, algae and its seasonal timing, Landsat surface temperature since 1984, depth and bottom type, eelgrass, shoreline type, and the water flowing in from the ocean, groundwater and streams.

The **3D** tab adds **PPLT AGIKS-psi**, a 3D model of the pond's whole surface watershed from 2022 lidar: the pond floor under the water, the shore and barrier beach, every tree 5 m (16 ft) and taller, land cover, and NOAA sea-level rise from today's high tide to +3 ft.

Produced by **PPLT AGIKS**, Pocasset Pokanoket Land Trust.

[![Map of Quonochontaug Pond showing water depth, eelgrass and monitoring sites](preview.jpg)](https://ryanpocasset.github.io/Quonochontaug/)

## What it shows

| Finding | Source |
|---|---|
| Algae peak in August–September. Median chlorophyll rose from 2.8 µg/L in 2007–2013 to 4.3 µg/L in 2014–2024 | URI Watershed Watch and the Salt Ponds Coalition: 882 samples from 4 sites |
| The open-water interior now stays above 20 °C for about 98 days a year, against 61 in 1984–1999 | Landsat Collection 2: 659 clear scenes, 1984–2026 |
| Mean depth 2.0 m; deepest point 4.8 m | NOAA NCEI CUDEM topobathy |
| Eelgrass covered 70.6 acres in 2012, 33.5 in 2016 and 50.5 in 2021 | RIGIS eelgrass mapping |
| About 5.5 ft³/s of fresh water reaches the pond, two-thirds of it up through the pond bottom and a third by 14 small mapped streams. The two stream mouths sampled carried 1.0–1.7 mg/L nitrate-N, against 0.008 in the pond | USGS SIR 2006–5271; RIGIS 1:5,000 streams; URI Watershed Watch sites WW477 and WW507 |
| The watershed covers 3,117 acres with the pond. Half its land is under tree canopy, with 127,784 trees 5 m (16 ft) and taller | USGS 3DEP lidar, 2022 (3D tab) |
| At 3 ft above today's high tide, 133 acres of land in the watershed flood and the water reaches 6 buildings | NOAA sea level rise data (3D tab) |

The Sources tab on the map lists every source and explains the methods.

## Link to a section

Add one of these to the end of the URL to open a specific view: `#3d`, `#findings`, `#algae`, `#temperature`, `#water`, `#floor`, `#inputs` or `#sources`. For example, https://ryanpocasset.github.io/Quonochontaug/#temperature opens the temperature findings.

## Embed it

In ArcGIS StoryMaps, add an **Embed** block and paste the live map URL.

On any other web page:

```html
<iframe src="https://ryanpocasset.github.io/Quonochontaug/" title="Quonochontaug Pond map"
        width="100%" height="720" style="border:0" loading="lazy"></iframe>
```

## Publish it

1. Create a public repository named `Quonochontaug`. Choose **Add file → Upload files** and drag in everything in this folder, keeping the `base`, `img`, `lib` and `psi` folders as they are.
2. In **Settings → Pages**, under **Build and deployment**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
3. The site goes live at the URL above within a few minutes.

If you use a different repository name, replace `Quonochontaug` in this README and in the `og:url` and `og:image` lines of `index.html`. Those two lines only control the preview image when the link is shared. The map itself loads every file by relative path, so it also works from a subfolder of another repository.

## Files

| Path | Contents |
|---|---|
| `index.html` | The page: layout, map, charts and text |
| `data.js` | Map layers and chart data |
| `base/` | NAIP aerial image of 3 August 2025, cut into tiles |
| `img/` | Depth and Landsat temperature overlays |
| `lib/` | Leaflet 1.9.4 map library |
| `psi/` | The 3D view (PPLT AGIKS-psi): its page, its data tiles and [`METHODS.md`](psi/METHODS.md), with methods, numbers and limits |
| `preview.jpg` | The screenshot above, also used when the link is shared |
| `.nojekyll` | Optional. Tells GitHub Pages to serve the files as they are |

## Credits

The data come from the public sources listed on the Sources tab: URI Watershed Watch and the Salt Ponds Coalition, RIDEM, RIGIS, NOAA, NRCS, USGS, USDA and EPA. Credit them when you reuse figures or layers. Leaflet is © Volodymyr Agafonkin and contributors, used under the BSD 2-Clause license in `lib/LEAFLET-LICENSE.txt`. The 3D view loads three.js r128 (MIT license) from cdnjs.

Built November 2026; 3D view added December 2026.

## License

© 2026 Pocasset Pokanoket Land Trust. All rights reserved. You're welcome to use the site, link to it and embed it unchanged with its credit; the code, text and data aren't licensed for reuse without permission. Third-party data and libraries keep their own terms. See [`LICENSE`](LICENSE).
