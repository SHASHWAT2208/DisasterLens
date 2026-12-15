
# STURM-Flood Dataset Exploration

## About

This folder contains my contribution for **DisasterLens Issue #41 – Acquire and Explore the Dataset**.

The purpose of this work is to explore the STURM-Flood dataset and understand its satellite images, GeoTIFF files, raster properties and flood masks.

## Files

- `flood_mapping.ipynb` – Jupyter notebook for dataset exploration and visualization.

## Dataset

The STURM-Flood dataset is available here:

- [Download dataset from Zenodo](https://zenodo.org/records/12748983)
- [Research paper](https://doi.org/10.1080/20964471.2025.2458714)

Download and extract the dataset separately. Place the extracted files inside a folder named `data` next to the notebook.

The dataset itself is not included in this repository.

## Requirements

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib rasterio jupyter
```

## How to Run

1. Download and extract the STURM-Flood dataset.
2. Place the extracted dataset inside a folder named `data`.
3. Install the required libraries.
4. Open a terminal in this folder.
5. Start Jupyter Notebook:

```bash
jupyter notebook
```

6. Open `flood_mapping.ipynb` and run the cells.

## What I Explored

The notebook covers the following tasks:

1. Finding GeoTIFF and CSV files.
2. Checking available dataset metadata.
3. Inspecting raster dimensions and band counts.
4. Checking data types, CRS and NoData values.
5. Displaying sample raster bands.
6. Finding possible flood mask files.
7. Examining pixel values in masks.
8. Visualizing masks and pixel-value distributions.
9. Checking whether two rasters share the same grid.

## Notes

- Band information should be verified using the official dataset metadata.
- Possible mask files should be checked before treating them as ground-truth labels.
- Image-mask pairs should be verified before comparing them.
- NoData pixels should be excluded from mask statistics.
- This contribution focuses on dataset exploration and visualization, not model training.

## References

- [STURM-Flood Dataset – Zenodo](https://zenodo.org/records/12748983)
- [STURM-Flood Research Paper (2025)](https://doi.org/10.1080/20964471.2025.2458714)
