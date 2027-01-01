## Quantitative Morphometric & Spatial Profiling of Histopathology Biopsies
An automated bio-image analysis pipeline designed to extract single-cell nuclear morphometry and quantify the spatial microenvironment from brightfield H&E whole-slide microscopy images (`CMU-1-Small-Region.svs`).

## Workflow Overview
1. **Tissue Preprocessing & Segmentation:** Optical density deconvolution (Hematoxylin isolation) and marker-controlled watershed segmentation executed in QuPath.
2. **Phenotypic Gating:** Separation of large epithelial/tumor-like nuclei (> 50 µm²) from compact stromal/lymphocytic populations (≤ 50 µm²).
3. **Spatial Proximity Modeling:** Applied a $k$-d tree (`scipy.spatial.cKDTree`) to calculate Euclidean nearest-neighbor distances and characterize spatial infiltration distributions.

## Results
- **Total Segmented Nuclei:** 3,794 cells
- **Large Nuclei (Epithelial/Tumor):** 129
- **Compact Stroma/Lymphocytes:** 3,665
- **Median Proximity:** 38.6 µm

![Spatial Analysis](spatial_architecture_figure.png)
