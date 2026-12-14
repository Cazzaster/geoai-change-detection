# GeoAI Change Detection

**Map where vegetation changed between two years from free Sentinel-2 imagery, with a cloud-native Python pipeline
that streams only the pixels it needs.**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Cazzaster/geoai-change-detection/blob/main/notebooks/change_detection.ipynb)
&nbsp;**[▶ Interactive web map](https://cazzaster.github.io/geoai-change-detection/)**

![Change polygons over the after-date NDVI](docs/change_polygons.png)

## Result (demo area: ~500 km² of farmland and rangeland in western Oklahoma, Aug 2023 → Aug 2024)

| | Areas ≥ 0.5 ha | Total |
|---|---|---|
| Vegetation loss | 144 | 1,157 ha |
| Vegetation gain | 164 | 1,073 ha |

A raw per-pixel threshold on this area gives ~240,000 changed pixels scattered as tens of thousands of specks.
Cloud masking, a same-season comparison and a minimum mapping unit turn that into ~300 clean, field-scale polygons,
mostly center-pivot fields that were planted one year and fallow the next.

## How it works

1. **Search**: query the public [Earth Search](https://earth-search.aws.element84.com/v1) STAC catalog for
   Sentinel-2 L2A scenes under 10% cloud.
2. **Pick dates**: group scenes by date and keep the clearest date that covers *every* MGRS tile the AOI touches,
   so an AOI on a tile seam isn't silently half-empty.
3. **Stream**: open each band as a Cloud Optimized GeoTIFF and clip to the AOI before reading, so only a few MB come
   over HTTP range requests instead of 10,980 × 10,980 px tiles. Mosaic across tiles.
4. **Mask**: drop cloud, cloud-shadow, cirrus, saturated and no-data pixels using the Scene Classification Layer.
5. **Compare**: NDVI for the *same season one year apart* (comparing June to September mostly measures the crop
   cycle, not change), on an identical pixel grid.
6. **Clean and vectorize**: threshold |ΔNDVI|, sieve out patches under 0.5 ha, label connected components, and
   vectorize with area and mean ΔNDVI per polygon. Loss and gain are kept separate.
7. **Publish**: GeoJSON (WGS84) plus before/after true-color images reprojected to Web Mercator, shown in a
   Leaflet map with a before/after fader. Hosted free on GitHub Pages.

![NDVI before, after and difference](docs/ndvi_before_after.png)

## Run it

**Colab (no setup):** click the badge above and *Run all*. Takes a few minutes.

**Locally:**

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute notebooks/change_detection.ipynb --output-dir . 
# or open it in Jupyter; run from the repo root so outputs land in data/
python -m http.server 8000   # then open http://localhost:8000 to see the web map
```

Change `BBOX`, the two seasons, `NDVI_THRESHOLD` or `MIN_AREA_HA` in the config cell to run anywhere Sentinel-2
covers (global, 2017 on).

## Repository

```
notebooks/change_detection.ipynb   the full pipeline, with outputs
data/                              outputs the web map reads (GeoJSON, before/after JPGs, run metadata)
index.html                         Leaflet web map (GitHub Pages)
docs/                              figures for this README
```

## Tech

Python · pystac-client · rioxarray / rasterio · GeoPandas · SciPy · Leaflet · STAC · COG · Sentinel-2 L2A ·
GitHub Pages · Google Colab

## Limitations and next steps

- It finds *where* vegetation changed, not *why*. On farmland most year-over-year change is crop rotation or fallow;
  telling that apart from real land conversion needs a classifier on top.
- Two dates per comparison can catch a field just before or after harvest. Seasonal median composites or a full
  time series would be more robust.
- Next: classify the type of change (random forest or a small U-Net on the polygons) and validate against an
  independent reference such as the USDA Cropland Data Layer.

## Data credits

Contains modified Copernicus Sentinel-2 data (2023, 2024), accessed via Element 84 Earth Search on AWS.
Web map basemap © Esri, Maxar, Earthstar Geographics.
