# Free High-Resolution Satellite Imagery Downloader (Google XYZ Tiles → GeoTIFF)

A lightweight Python tool that downloads free, very-high-resolution satellite basemap imagery (down to ~0.15 m/pixel at zoom 20) for any bounding box, by pulling and mosaicking XYZ map tiles directly from Google's tile servers — no paid high-resolution imagery API required.

## Sample Output

![Sample high-resolution satellite clip — Uttarkashi district, Uttarakhand](satellite_clip1_sample.jpg)

*Zoom 20 clip over a village settlement in Uttarkashi district, Uttarakhand — individual rooftops, terraced fields, and forest cover are clearly resolvable.*

## Overview

1. **Define an AOI** as a bounding box (WGS84) and a zoom level
2. **Compute which XYZ tiles cover the AOI** using `mercantile`
3. **Download each tile** from Google's tile server, with retry logic and a browser-like User-Agent (Google's tile endpoint often rejects the default `requests` user agent)
4. **Stitch all tiles into one mosaic** in Web Mercator (EPSG:3857), building the correct georeferencing transform from the tile grid bounds
5. **Write the mosaic to a temporary GeoTIFF**, then **clip it exactly to the AOI bounding box** using `rasterio.mask`
6. **Export both a georeferenced GeoTIFF and a plain JPG**, and plot the clipped result

## Resolution Reference

| Zoom | Resolution at Equator | Approx. Resolution at 30°N |
|:---:|:---:|:---:|
| 10 | ~153 m/px | ~132 m/px |
| 13 | ~19 m/px | ~17 m/px |
| 16–17 | building-level detail | building-level detail |
| 20 | sub-meter | sub-meter |

Higher zoom levels mean more tiles (and more requests) for the same AOI — the notebook prints tile-download progress so you can gauge how large a pull you're requesting before it runs.

## Method Notes

- **`lyrs=y` (hybrid: imagery + labels) vs. `lyrs=s` (pure imagery, no labels)** — both Google tile URL patterns are documented in the notebook; use `lyrs=s` if you want a clean image without street/place labels overlaid.
- **User-Agent spoofing is necessary, not optional** — Google's tile servers reject requests carrying Python's default `requests` User-Agent string, so a standard browser UA is set explicitly on every request.
- **Failed tiles degrade gracefully**: after `MAX_RETRIES` failed attempts, a tile is replaced with a solid black placeholder rather than crashing the whole mosaic — worth checking output imagery for black patches if a run had network issues.
- **Georeferencing is computed from tile grid math, not guessed**: the mosaic's affine transform is derived directly from `mercantile.xy_bounds()` on the corner tiles, giving an accurate EPSG:3857 GeoTIFF — not just an unreferenced image.
- **Clipping uses the same spherical Web Mercator projection math as the tiling scheme itself** (`mercantile.xy()`) to convert the WGS84 bounding box into EPSG:3857 coordinates for the `rasterio.mask` clip, keeping the clip boundary consistent with how the tiles were originally indexed.
- **JPG output has no embedded georeferencing** — only the GeoTIFF is spatially usable in GIS software; the JPG is for quick visual sharing/inspection only.

## Tech Stack

- `mercantile` — XYZ tile ↔ geographic coordinate conversion
- `requests` — tile download
- `Pillow` (`PIL`) — image stitching
- `rasterio` — GeoTIFF writing, clipping
- `numpy` — array handling
- `matplotlib` — result visualization

## Repository Structure

```
.
├── Python_downloading_high_resolution_data.ipynb   # Main downloader notebook
├── satellite_clip1_sample.jpg                        # Sample output image
└── README.md
```

## Getting Started

```bash
pip install mercantile requests pillow rasterio numpy matplotlib
```

Set `BBOX` (west, south, east, north in WGS84) and `ZOOM`, then run all cells. No API key or account required.

## Important Notes on Usage

- This pulls tiles from Google's **public map tile endpoint**, not the licensed Google Maps/Earth imagery API — this is a common, widely-used technique, but it sits outside Google's official supported API terms of service, so it's best suited for research/prototyping rather than production or commercial use. For sanctioned high-resolution commercial access, Google's Maps Platform Static/Tiles API (paid) is the compliant alternative.
- Large AOIs at high zoom levels can require downloading a very large number of individual tiles — be mindful of request volume and rate limits.

## Possible Extensions

- Batch-download tiles for a list of AOIs (e.g. multiple PMGSY habitation locations) in one run
- Add a `lyrs=s` (no-labels) toggle as a notebook parameter rather than a separate documented URL
- Cache downloaded tiles locally to avoid re-fetching on repeated runs over overlapping AOIs
- Feed the clipped high-resolution imagery into the supervised classification workflow from the companion raster notebook for finer building/settlement-level land-cover mapping

## License

Add a license of your choice (e.g., MIT) here.
