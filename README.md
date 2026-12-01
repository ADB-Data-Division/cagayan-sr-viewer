# Cagayan super-resolution viewer

Interactive map of Sentinel-2 imagery over Cagayan (Philippines), super-resolved from 10 m to 2.5 m
with sen4x. Composite around 11 April 2026.

**Open the map: https://adb-data-division.github.io/cagayan-sr-viewer/**

Drag the white handle to compare two layers; choose the layers with the two menus at the top.

| Layer | What it is |
| --- | --- |
| Sentinel-2 input (10 m) | Mean of the eight Sentinel-2 revisits used as input |
| Stage 1 SR (2.5 m) | The faithful product: stays close to the input radiometry |
| Stage 2 SR (2.5 m) | Sharper, but its fine texture is generated |
| Stage 1 / Stage 2, before date harmonisation | The same products without the brightness matching between acquisition dates |

Notes

- Areas imaged on dates other than 11 April are brightness-matched to 11 April. The "before" layers
  show the result without that step.
- Open water is not included.
- True colour, the same fixed stretch for every layer (reflectance / 0.25, gamma 0.8).
- A link keeps the position and the chosen layers, for example
  `?l=stage2_v1&r=stage2_sr#12/17.62/121.72`.

How it is hosted

- This repository holds only the page (`index.html`) and the area outline (`aoi.geojson`).
- The map tiles are PMTiles archives (170 to 220 MB each, above GitHub's 100 MB file limit). They are
  served from a public Backblaze B2 bucket, which allows requests from `adb-data-division.github.io`.

Contains modified Copernicus Sentinel data 2026.
