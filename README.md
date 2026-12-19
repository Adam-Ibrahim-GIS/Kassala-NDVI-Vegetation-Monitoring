# Kassala State NDVI Vegetation Monitoring (2017–2025)

**Multi-Year Vegetation Monitoring and Change Detection Using Sentinel-2, Google Earth Engine, Python, and Geemap**

![Project](figures/study_area_map.png)

## 1. Project Overview

This project focuses on monitoring vegetation conditions and analyzing vegetation dynamics across Kassala State, eastern Sudan, over the period 2017–2025.

The analysis uses Sentinel-2 satellite imagery and the Normalized Difference Vegetation Index (NDVI) to assess vegetation conditions, examine annual variations, and identify spatial changes in vegetation cover.

Google Earth Engine (GEE) is used for satellite data processing and large-scale geospatial analysis, while Python and Geemap support data handling, visualization, statistical analysis, and result presentation.

## 2. Study Area

The study area is Kassala State, located in eastern Sudan.

- **Country:** Sudan
- **Study Area:** Kassala State
- **Geographic Coverage:** Approximately 49,374.94 km²
- **Monitoring Period:** 2017–2025
- **Satellite Data:** Sentinel-2

## 3. Project Objectives

The main objectives are:

- Monitor vegetation conditions across Kassala State from 2017 to 2025.
- Calculate annual NDVI using Sentinel-2 satellite imagery.
- Analyze spatial and temporal variations in vegetation conditions.
- Compare vegetation conditions between the initial and final monitoring years.
- Identify areas showing positive and negative NDVI changes.
- Produce geospatial maps and statistical outputs to support environmental monitoring and land management.

## 4. Data Sources

| Dataset | Description |
|---|---|
| Sentinel-2 | Multispectral satellite imagery |
| Kassala State Boundary | Administrative boundary defining the study area |
| Google Earth Engine | Cloud-based satellite data processing |

**Satellite imagery:** Sentinel-2 Surface Reflectance Harmonized (COPERNICUS/S2_SR_HARMONIZED).

Administrative boundaries are used to clip and restrict the analysis to Kassala State.

## 5. Methodology and Workflow

The project follows these main processing stages:

### Step 1: Study Area Preparation

- Load the Kassala State administrative boundary.
- Define the geographical extent of the study area.
- Prepare the boundary for spatial filtering and image clipping.

### Step 2: Sentinel-2 Data Collection

- Access Sentinel-2 imagery through Google Earth Engine.
- Filter imagery by the study area and monitoring period.
- Apply cloud-related filtering.
- Organize satellite imagery into annual collections.

### Step 3: NDVI Calculation

NDVI is calculated using the Near-Infrared (NIR) and Red spectral bands:

\[
NDVI = \frac{NIR-Red}{NIR+Red}
\]

For Sentinel-2:
- NIR: Band B8
- Red: Band B4

NDVI values generally range from -1 to +1, with higher positive values commonly indicating greater vegetation presence.

### Step 4: Annual NDVI Analysis

- Generate annual NDVI datasets for 2017–2025.
- Calculate annual vegetation index statistics.
- Examine variations in vegetation conditions over time.

### Step 5: NDVI Change Detection

Compare the NDVI datasets for 2017 and 2025:

\[
NDVI_{Change}=NDVI_{2025}-NDVI_{2017}
\]

Positive values indicate an increase in NDVI, while negative values indicate a decrease.

### Step 6: Visualization and Export

- Generate NDVI thematic maps.
- Visualize vegetation changes.
- Export statistical results in CSV format.
- Prepare geospatial outputs for further analysis in GIS software.

## 6. Technologies and Tools

- **Google Earth Engine:** Satellite data processing and geospatial analysis.
- **Python:** Data processing and automation.
- **Geemap:** Interactive geospatial visualization.
- **Jupyter Notebook:** Development and documentation.
- **Pandas and NumPy:** Statistical analysis and data manipulation.
- **QGIS:** Potential integration and visualization of exported geospatial results.

## 7. Project Results

The project includes the following analytical outputs:

- Sentinel-2 image collection statistics for 2017–2025.
- Annual NDVI datasets.
- NDVI comparison between 2017 and 2025.
- Spatial NDVI change detection.
- Statistical results exported in CSV format.
- Thematic maps and visualization products.

**Annual Sentinel-2 image counts:**

| Year | Image Count |
|---|---:|
| 2017 | 333 |
| 2018 | 196 |
| 2019 | 636 |
| 2020 | 632 |
| 2021 | 608 |
| 2022 | 605 |
| 2023 | 690 |
| 2024 | 577 |
| 2025 | 863 |

*Note: These counts represent the filtered Sentinel-2 image collection and not the number of annual NDVI output images.*

### Selected Maps and Visualizations

Final maps and statistical charts will be presented in the `figures/` and `outputs/` directories.

## 8. Repository Structure

See the repository directory structure for notebooks, scripts, documentation, figures, and processed outputs.

## 9. Installation and Requirements

Clone the repository:

```bash
git clone https://github.com/Adam-Ibrahim-GIS/Kassala-NDVI-Vegetation-Monitoring.git

cd Kassala-NDVI-Vegetation-Monitoring
```

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Authenticate Google Earth Engine:

```python
import ee
ee.Authenticate()
ee.Initialize(project='YOUR-GEE-CLOUD-PROJECT')
```

Open the notebooks directory and run the notebooks in the documented workflow order.

**Important:** Access to Google Earth Engine and an authorized Google Cloud project are required. The original private Earth Engine assets are not included in this repository.

## 10. Limitations and Considerations

- Satellite image availability and cloud conditions vary between years.
- Cloud filtering and image compositing can affect annual NDVI comparisons.
- NDVI is an indicator of vegetation greenness and does not directly measure biomass or vegetation health.
- Results should be interpreted alongside rainfall, land-use, and other environmental information when available.

## 11. Future Improvements

- Integrate rainfall and climate datasets.
- Add seasonal vegetation monitoring.
- Compare NDVI with other vegetation indices such as EVI and SAVI.
- Develop an interactive vegetation monitoring dashboard.
- Integrate additional GIS datasets for environmental assessment.

## 12. Author

**Adam Ibrahim Hassan**

GIS Specialist | Remote Sensing Specialist | GIS Developer

**Technical Interests:** Remote Sensing, Geospatial Analysis, Environmental Monitoring, Google Earth Engine, Python, and Web GIS.

## 13. License

This project is intended for educational, research, and professional portfolio purposes.

See the `LICENSE` file for licensing terms.

## 14. Acknowledgements

- European Space Agency (ESA) – Sentinel-2 Satellite Programme.
- Google Earth Engine – Cloud-based geospatial processing platform.
- Geemap – Python package for interactive Earth Engine visualization.

---

**Keywords:** NDVI, Vegetation Monitoring, Remote Sensing, Sentinel-2, Google Earth Engine, Python, Geemap, Kassala State, Sudan.
