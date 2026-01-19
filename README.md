# Automatic Road Centerline Extraction

## Overview
This project extracts road centerlines from AI-generated raster skeletons and enriches them with OpenStreetMap (OSM) attributes.

## Final Outputs
- roads_centerlines_final_clean.geojson
- roads_centerlines_enriched.geojson

## Methodology
1. Skeleton raster extraction
2. Vectorization into LineStrings
3. Topology cleanup
4. Duplicate removal
5. Length filtering
6. OSM spatial join
7. Confidence score computation

## Confidence Score
confidence = length(segment) / max_length

## Limitations
- No deep learning segmentation
- No accuracy metrics
- Heuristic confidence
- CRS metadata warning (GeoJSON export)

## Environment
- Python (geopandas, rasterio, shapely)
- QGIS 3.x
## Submission Guidelines

- **Repository Link:**  
  https://github.com/007anurag/RoadvisionAi-Road-Extraction-

- **Execution Instructions:**  
  Provided in this README under the “Execution Instructions” section.

- **Sample Outputs:**  
  Included in this repository:
  - `roads_centerlines_enriched.geojson`

- **Hardware Used:**  
  - CPU: Intel Core i7  
  - GPU: Not used  
  - RAM: 16 GB  
  - OS: Windows 11  
