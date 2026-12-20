# Kassala State NDVI Vegetation Monitoring (2017–2025)

Multi-year vegetation monitoring and NDVI change detection in Kassala State, Sudan, using Sentinel-2, Google Earth Engine, Python and Geemap.

## Project overview
This project processes Sentinel-2 Surface Reflectance imagery to calculate NDVI, generate annual mean composites for 2017–2025, compare 2017 and 2025, and classify NDVI change.

## Study area
- **Location:** Kassala State, eastern Sudan
- **Reported area:** approximately 49,374.94 km² (from the source notebook's Earth Engine geometry calculation)
- **Monitoring period:** 2017–2025
- **Satellite collection:** `COPERNICUS/S2_SR_HARMONIZED`

## Workflow
1. `01_Data_Collection.ipynb` – boundary, Sentinel-2 collection and image availability.
2. `02_Sentinel2_Preprocessing.ipynb` – SCL-based cloud and invalid-pixel masking.
3. `03_NDVI_Calculation.ipynb` – NDVI calculation from B8 and B4.
4. `04_Annual_NDVI_Analysis.ipynb` – annual mean NDVI composites.
5. `05_NDVI_Change_Detection.ipynb` – 2025 minus 2017, threshold classification and area summary.
6. `06_Visualization_and_Export.ipynb` – maps and GeoTIFF exports.

## Temporal interpretation
The source workflow uses June–October to count available Sentinel-2 images by year, while annual NDVI composites use the full calendar year (January–December). These are different temporal summaries and should not be conflated.

## NDVI
NDVI is calculated as:

`NDVI = (B8 - B4) / (B8 + B4)`

- B8: Near Infrared (NIR)
- B4: Red

## Change detection
`NDVI_Change = NDVI_2025 - NDVI_2017`

The classification threshold is ±0.05:
- Class 0: stable (between -0.05 and +0.05)
- Class 1: improvement (greater than +0.05)
- Class 2: degradation (less than -0.05)

Percentages in the change summary are relative to the classified area. Masked/no-data pixels may cause the classified-area sum to be lower than the administrative area.

## Recorded results from the source notebook

### Sentinel-2 image availability (June–October)

| Year | Image count |
|---:|---:|
| 2017 | 333 |
| 2018 | 196 |
| 2019 | 636 |
| 2020 | 632 |
| 2021 | 608 |
| 2022 | 605 |
| 2023 | 690 |
| 2024 | 577 |
| 2025 | 863 |

### Recorded change-class areas

| Class | Category | Area (km²) | Share of classified area |
|---:|---|---:|---:|
| 0 | Stable vegetation | 39,424.19 | 80.13% |
| 1 | Vegetation improvement | 7,760.21 | 15.77% |
| 2 | Vegetation degradation | 2,018.95 | 4.10% |

These are values recorded in the uploaded notebook, not independently recomputed during packaging. They should be validated against the final projection, scale and no-data handling before being presented as definitive research findings.

## Requirements
Install dependencies:

```bash
pip install -r requirements.txt
```

Authenticate and initialize Earth Engine when prompted. The notebooks refer to the original Earth Engine project and private asset:

`projects/YOUR_PROJECT_NAME/assets/Kassala_StudyArea`

Users must replace these values with their own authorized Earth Engine project and boundary asset if they do not have access. The boundary asset and source imagery are not included in this repository.

## Important validation notes
- The source notebook recorded 13,270 Sentinel-2 images after spatial, temporal and metadata cloud filtering.
- It recorded 9 annual NDVI composites for 2017–2025.
- The area summary recorded approximately 49,203.35 km² classified, versus approximately 49,374.94 km² for the administrative geometry. Check masked pixels, projection and scale before publishing area figures as definitive.
- The source notebook's NDVI 2017 export task was `READY` when recorded. `READY` means queued, not completed.
- The composite's reported default projection was EPSG:4326 with a 1-degree transform. Review projection and scale choices for final raster exports and area calculations.

## Repository structure
- `notebooks/` – six workflow notebooks.
- `figures/` – final figures for the README.
- `outputs/maps/` – optional map exports.
- `outputs/statistics/` – statistical tables.
- `data/boundaries/` – boundary data notes; source boundary is not distributed.
- `docs/` – methodology and data-source documentation.

## Author
**Adam Ibrahim Hassan**  
GIS Specialist | Remote Sensing Specialist | GIS Developer

## License
Add a license only after deciding how the code and derived outputs may be reused. Do not apply a license to third-party or restricted datasets.
