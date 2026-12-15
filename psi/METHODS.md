# AGIKS-psi: Quonochontaug Pond watershed in 3D — methods

PPLT AGIKS, Pocasset Pokanoket Land Trust, December 2026.

This note says how the 3D view in `psi/` was built, what each number on the 3D tab means, and where the model falls short. Every number below is stored in `data/scene.json` under `stats`, with the key given in the table.

## Extent

The scene is the pond's surface watershed buffered by 150 m, plus the barrier beach and the nearshore out to 650 m: 4,632 acres in 102 tiles of 500 m. Coordinates are NAD83 / UTM zone 19N (EPSG:26919); heights are metres above NAVD88, shown in feet and metres.

## Watershed line

No Quonochontaug Pond watershed boundary is published; RIGIS has only the HUC-12, which joins the pond to Ninigret. The line here was traced on the USGS 1 m ground model from the 2022 lidar. The RIGIS 1:5,000 streams were burned 3 m into the ground model so that they pass through road culverts. Depressions were then filled by priority flood, flow was routed cell to cell (D8), and every cell that drains to the pond was kept, with the barrier and breachway added. The result is 3,117 acres with the pond, 2,348 of them land. No mapped stream crosses the line. Groundwater can reach the pond from farther north than the surface divide (USGS SIR 2006–5271), and this line does not show that.

## Ground and pond floor

On land the ground is the USGS 1 m model from the 2022 Rhode Island lidar. Under the pond and the ocean it is NOAA NCEI CUDEM topobathy at 1/9 arc-second (the 2018 Rhode Island tile, filled at the far west by the 2016 tile). The two are joined at the shoreline and sampled on a 2 m grid, 251 × 251 points per tile, with a 10 m overview of the whole scene for distant views. The pond floor's lowest point is 4.79 m below NAVD88, which is 17 ft (5.2 m) under today's average high tide.

## Photos

The summer photo is USDA NAIP, flown 11 July 2023 (0.3 m, read from Microsoft Planetary Computer). The leaf-off photo is the RIGIS March 2026 orthophotography (3-inch, read from URI EDC's image server). Both were resampled to 0.6 m and draped at 768 pixels per tile.

## Lidar

USGS 3DEP Rhode Island statewide 2022 (QL1), read from the USGS public copy on AWS as Entwine point tiles: 8,527 tiles of points, 1.9 GB, about 15.5 points per square metre. The points carry only classes 1 (unclassified), 2 (ground), 7 and 18 (noise); there are no building or vegetation classes, so buildings and trees were found here. Heights were checked against the USGS 1 m model: ground points sit a median of 0.001 m above it (median absolute deviation 0.013 m). The points mode ships 5.0 million lidar points: mostly the highest point in each cell (23% of 18.5 million), with a thinner sample of the rest.

## Trees

A canopy height model at 0.5 m was built from the highest non-noise return in each cell minus the ground. It was smoothed (Gaussian, σ 0.5 m), and treetops were found as local maxima in a window that widens with height: 2.5 m below 12 m, 4.5 m from 12 to 22 m, and 6.5 m above. Crowns were then grown from the treetops by marker-controlled watershed segmentation within the canopy. A crown is kept when it is at least 5 m tall with at least 3 m² of area. Its height is the highest canopy cell in it, and its radius comes from its area (at most 14 m). A crown is evergreen when most of it is green in the March 2026 photo: excess green, 2G − R − B over R + G + B, above 0.0413, the Otsu split over all crowns. Four "crowns" of 43–53 m were left out as not trees: one beside a house where the photo shows no tall tree, and three together in woods in the north of the watershed, 13–20 m taller than any tree kept. The tallest tree kept is 30 m (98 ft).

## Land cover

Each 1 m cell gets one of nine classes. Later rules override earlier ones in this order:

1. **Pavement and bare ground** to start.
2. **Grass and lawn**: under 0.8 m and green (NAIP NDVI at least 0.06), or a bright lidar ground return (intensity at least 1,177, the Otsu split of low dry ground) with NDVI at least −0.06 and a photo that is not bright.
3. **Shrub**: 0.8–5 m and green (NDVI at least 0.05).
4. **Trees**: 5 m and taller, and green or open to the ground (leaf-off lidar). Evergreen as for crowns.
5. **Beach and dune**: low, not green and bright, on the RIGIS coastal barrier polygons or within 150 m of the open sea.
6. **Salt marsh**: (a) low ground from 0.6 m below to 1.6 m above NAVD88, within 300 m of tidal water, flooding by +3 ft, and green or bright to the lidar; and (b) marsh platforms that go under at today's high tide. For these, the lidar must have reached the ground in at least half of the surrounding 3 × 3 cells, at 0.35 m below to 1.6 m above NAVD88, and the March photo must show dormant marsh grass: R − B over R + G + B above 0.13, the Otsu split between marsh and bare flats in the flood-tidal delta. The July 2023 photo was flown with the marsh under water, so its greenness could not find these.
7. **Open water**: under water at today's high tide in NOAA's mapping and not marsh, small flat ponds that return little lidar and are not green, and the open sea.
8. **Buildings**: cores at least 2.5 m above the ground, solid (under 8% ground returns around them), not green (NDVI under 0.10), smooth and at least 15 m². Each core was then grown into raised (at least 1.8 m), solid, non-green cells up to 6 m out, so whole roofs are covered. That gives 1,235 buildings in the view, with a median footprint of 151 m².

Thresholds for NDVI are low because NAIP 2023 reads low here: the median tree crown has an NDVI of 0.215. They were set from cells the lidar marks as trees, low dry ground and roofs.

## Sea-level rise

Water levels come from NOAA Office for Coastal Management's sea level rise depth rasters for Rhode Island, from 0 to +3 ft above mean higher high water (MHHW) in half-foot steps. NOAA floods only land connected to the ocean. MHHW here is 0.38 m above NAVD88 (NOAA's ground model plus the 0 ft depth), the same at the pond and the ocean to within about 0.03 m, so one water surface is used per step: 0.38, 0.53, 0.69, 0.84, 0.99, 1.14 and 1.29 m. Each 2 m cell stores the first step that floods it. "Land under water" counts cells that are dry at today's high tide and wet at the step. A building counts as reached once water covers at least a tenth of its footprint.

## Layers from the pond map

Eelgrass (RIGIS 2012, 2016, 2021), the Landsat surface temperature patterns and the URI Watershed Watch and EPA sites are the same as on the pond map's Map tab. The temperature layer shows each spot's average offset from the open-water interior; the grey band along the shore marks masked shoreline pixels, since Landsat thermal pixels are 100–120 m. Streams are the RIGIS 1:5,000 lines, unlabelled.

## Place names and go-to views

Points, beaches and Bills Island are named from USGS GNIS; brooks and coves take the names of the URI Watershed Watch sites there (Harmonic Brook, Ninigret Cove Brook, Shady Harbor Brook, Mud Cove, Yacht Basin, Judge's Rock). The inlet views sit where the RIGIS 1:5,000 streams meet the pond; the largest stream networks reach it at Harmonic Cove (4.1 km of mapped stream) and the north shore of the west arm (3.6 km and 1.2 km), which have no names in GNIS or the National Hydrography Dataset. Each close-up looks at its feature from over the water.

## Numbers on the 3D tab

| Number | Value | `stats` key |
|---|---|---|
| Watershed with the pond | 3,117 acres | `ws_acres` |
| Land in the watershed | 2,348 acres | `ws_land_acres` |
| Pond | 769 acres | `pond_acres` |
| Trees 5 m and taller in the watershed | 127,784 (207,675 in the view) | `trees_ws`, `trees_scene` |
| Evergreen trees in the watershed | 4,496 | `ever_ws` |
| Tallest tree in the watershed | 98 ft (29.9 m) | `tallest_ft`, `tallest_m` |
| Median tree height in the watershed | 17.0 m | `median_h_m` |
| Watershed land under tree canopy | 50.1% | `canopy_share` |
| Watershed land in buildings and pavement | 18.7% | `dev_share` |
| Deepest water at today's high tide | 17 ft (5.2 m) | `deep_ft`, `deep_m` |
| Buildings in the view / in the watershed | 1,235 / 919 | `buildings_scene`, `buildings_ws` |

Land cover in the watershed, acres (`lc_acres_ws`): open water 829.1, salt marsh 63.0, beach and dune 119.5, grass and lawn 321.9, shrub 210.2, deciduous trees 1,076.3, evergreen trees 69.7, buildings 36.9, pavement and bare ground 390.5.

Sea-level rise (`flood`):

| Above today's high tide | Watershed land under water | Buildings reached in the view |
|---|---|---|
| +0.5 ft | 37.2 acres | 0 |
| +1 ft | 59.0 acres | 0 |
| +1.5 ft | 77.7 acres | 0 |
| +2 ft | 97.6 acres | 3 |
| +2.5 ft | 116.5 acres | 4 |
| +3 ft | 132.8 acres | 6 |

## Limits

- Nothing here is field-checked. Crowns, leaf type and land cover come from remote sensing. Touching crowns can merge, and trees under taller canopy are not counted.
- Crown shapes and trunks in the view are drawn for looks; only position, height and width come from the lidar.
- Buildings are roofs found in the lidar, not an official footprint layer. Roofs under trees, very small sheds and green roofs are missed.
- Flooding is NOAA's mapping of high tide, without storm surge, waves or erosion. Low areas that do not connect to the ocean stay dry here, and NOAA's mapping confidence varies from place to place.
- The watershed line follows the land surface, not groundwater.

## Sources

- USGS 3DEP lidar, Rhode Island statewide 2022: <https://rockyweb.usgs.gov/vdelivery/Datasets/Staged/Elevation/LPC/Projects/RI_Statewide_D22/> (read from <https://registry.opendata.aws/usgs-lidar/>)
- USGS 1 m DEM from the same lidar: <https://prd-tnm.s3.amazonaws.com/index.html?prefix=StagedProducts/Elevation/1m/Projects/RI_Statewide_D22/>
- NOAA NCEI CUDEM 1/9 arc-second topobathy: <https://coast.noaa.gov/htdata/raster2/elevation/NCEI_ninth_Topobathy_2014_8483/>
- NOAA sea level rise data and methods: <https://coast.noaa.gov/slrdata/>, <https://coast.noaa.gov/data/digitalcoast/pdf/slr-inundation-methods.pdf>
- USDA NAIP 2023: <https://planetarycomputer.microsoft.com/dataset/naip>
- RIGIS orthophotography, March 2026: <https://maps.edc.uri.edu/rigis/rest/services/IMG/RI_202603_RGB_3in_web/ImageServer>
- RIGIS 1:5,000 streams: <https://services2.arcgis.com/S8zZg9pg23JUEexQ/arcgis/rest/services/HYDRO_Streams_5K_spf/FeatureServer>
- RIGIS coastal barriers: <https://services2.arcgis.com/S8zZg9pg23JUEexQ/arcgis/rest/services/HYDRO_Coastal_Barriers_spf/FeatureServer>
- USGS SIR 2006–5271, ground-water flow in the Salt Pond region: <https://pubs.usgs.gov/sir/2006/5271/>
- USGS GNIS place names: <https://carto.nationalmap.gov/arcgis/rest/services/geonames/MapServer>
- three.js r128 (MIT licence): <https://threejs.org/>

## Files

- `index.html`: the viewer. Open it with `?view=breachway` (any go-to view: `overview`, `moraine`, `deep`, `barrier`, `harmonicbrook`, `westarm`, `ninigretcove`, `shadyharbor`, `mudcove`, `quahaug`, `harmonic`, `wheat`, `delta`, `bills`, `eastbasin`, `neck`), `&mode=naip|leafoff|lc|relief`, `&trees=crowns|points|off`, `&level=0..3` (feet, half steps) and `&ve=1|2|3|5`. `?embed=1` hides the header for the pond map's 3D tab.
- `data/scene.json`: tiles, water levels, classes, lines, labels, views, numbers and the About text.
- `data/ov_*`: the 10 m overview (heights, classes and flood steps, photos).
- `data/t/{i}_{j}.*` per 500 m tile: `g.bin` heights (2 m), `a.bin` land cover (1 m) with flood steps and flags (2 m), `n.webp` and `o.webp` photos, `t.bin` crowns, `p.bin` lidar points. The `.bin` files are gzip-compressed.

© 2026 Pocasset Pokanoket Land Trust. All rights reserved. The source lidar, elevation, imagery and flood data stay available from their providers under their own terms.
