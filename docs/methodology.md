# Methodology

The project filters Sentinel-2 Surface Reflectance Harmonized imagery to the Kassala State boundary and the 2017–2025 period. A metadata cloud-percentage filter is applied, followed by a pixel-level mask based on the Scene Classification Layer (SCL).

NDVI is calculated from Sentinel-2 B8 and B4. Annual mean NDVI composites use all available filtered images within each calendar year. Change detection is calculated as the 2025 annual mean minus the 2017 annual mean. A ±0.05 threshold is used to classify stable, improved and degraded NDVI.

See the notebooks for executable details and validation notes. Projection, scale, cloud-mask class choices and masked-pixel effects should be reviewed before publication-grade area estimates are reported.
