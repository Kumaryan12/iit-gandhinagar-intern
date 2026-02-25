# Earth Observation: Delhi Airshed Land-Use Classification

##  Project Overview

This project builds an end-to-end geospatial AI pipeline to classify land-use patterns within the Delhi-NCR region using Sentinel-2 RGB image patches and ESA WorldCover 2021 land-cover data.

The objective is to:

1. Perform spatial filtering of satellite image patches within Delhi-NCR.
2. Assign land-use labels using dominant ESA land-cover classes.
3. Train a CNN model for supervised land-use classification.
4. Evaluate model performance using accuracy, F1-score, and confusion matrix.

---

##  Q1: Spatial Reasoning & Filtering

### Steps Performed:

- Loaded `delhi_ncr_region.geojson`.
- Reprojected boundary to **EPSG:32644** (UTM Zone 44N) for metric accuracy.
- Created a **60 × 60 km uniform grid**.
- Overlaid the grid on NCR boundary.
- Converted RGB image filenames (lat_lon.png) into GeoDataFrame points.
- Filtered image centers within NCR boundary using spatial join.

### Results:

- Total images before filtering: **9216**
- Images inside Delhi-NCR: **8015**

---

##  Q2: Label Construction & Dataset Preparation

### Land-Cover Label Assignment

For each RGB image (128×128 pixels, 10m resolution):

- Extracted corresponding 128×128 patch from `worldcover_bbox_delhi_ncr_2021.tif`.
- Computed dominant land-cover class using statistical mode.
- Mapped ESA classes to simplified categories:

| ESA Code | Simplified Label |
|-----------|------------------|
| 10, 20, 30 | Vegetation |
| 40 | Cropland |
| 50 | Built-up |
| 80 | Water |
| 90 | Others |

Due to extremely low representation, `Water` and `Others` were removed before training.

### Final Class Distribution

| Class | Count |
|--------|-------|
| Cropland | 5471 |
| Built-up | 1780 |
| Vegetation | 755 |

### Dataset Split

- 60% Training
- 40% Testing
- Stratified split to preserve class distribution

---

##  Q3: Model Training & Evaluation

### Model Used

- **ResNet18 (pretrained on ImageNet)**
- Final fully connected layer replaced for 3-class classification.
- Used **weighted CrossEntropyLoss** to handle class imbalance.

### Training Configuration

- Optimizer: Adam
- Learning Rate: 0.001
- Epochs: 5
- Batch Size: 32

### Evaluation Metrics

- Accuracy
- Weighted F1-score
- Confusion Matrix

### Results

- **Accuracy:** 74.87%
- **Weighted F1-score:** 76.32%

### Confusion Matrix

| True \ Pred | Built-up | Cropland | Vegetation |
|-------------|----------|----------|------------|
| Built-up | 649 | 51 | 12 |
| Cropland | 420 | 1544 | 225 |
| Vegetation | 95 | 2 | 205 |

### Interpretation

- Built-up areas are classified with high precision.
- Cropland and Vegetation show moderate confusion in peri-urban regions.
- Class imbalance was mitigated using weighted loss.
- RGB-only input limits discrimination in mixed land-use areas.

---

##  Technologies Used

- Python
- GeoPandas
- Rasterio
- PyTorch
- scikit-learn
- Matplotlib / Seaborn

---

##  Use of AI Assistance

ChatGPT (OpenAI) was used as a coding and debugging assistant during development. It was primarily used to:

- Clarify geospatial concepts (CRS, raster window extraction).
- Assist in structuring the PyTorch CNN training pipeline.
- Help debug runtime errors.
- Improve documentation clarity.

All design decisions, data processing steps, and final interpretations were independently understood and verified by the author.

---

##  Key Learnings

- Importance of CRS selection for metric-based spatial analysis.
- Raster window extraction using coordinate bounds.
- Handling class imbalance in supervised learning.
- Interpreting confusion matrices in geospatial classification tasks.

---

##  Conclusion

This project demonstrates a complete geospatial AI workflow integrating spatial reasoning, raster processing, and deep learning for land-use classification in an urban airshed environment.
