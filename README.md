# Brain-MRI-Atlas-Mapping: Automated Lesion Localization Tool

This tool has been rigorously tested on the ISLES'24 (Ischemic Stroke Lesion Segmentation) dataset for precise infarct localization.

## Overview
This repository contains a robust Python framework designed for the automated localization and quantification of brain lesions (e.g., ischemic stroke infarcts) using standard neuroimaging atlases.

The tool processes **binary lesion masks** (NIfTI format) and maps them onto probabilistic atlases (such as Harvard-Oxford Cortical/Subcortical and JHU White Matter) to determine the precise anatomical location and volumetric burden of the lesion.

> **⚠️ IMPORTANT:** This tool operates on binary masks (segmentations), NOT raw MRI scans.

## Key Features
* **Multi-Atlas Support:** Automatically maps lesions across multiple atlases simultaneously (Cerebellum, Subcortical, Cortical, White Matter).
* **Vectorized Processing:** Utilizes `numpy` vectorization for efficient, high-speed voxel-wise comparison, avoiding slow iterative loops.
* **Hemisphere Detection:** Automated logic to classify lesions as Left-Hemisphere, Right-Hemisphere, or Bilateral based on voxel distribution.
* **Quantification:** Provides detailed output including:
    * Absolute voxel counts per region.
    * Percentage overlap relative to total lesion volume.
    * Unique voxel coverage analysis (handling overlapping atlas definitions).
* **ISLES'24 Compatible:** Optimized for processing stroke lesion masks from the ISLES challenge datasets.

## Input Requirements
To ensure accurate mapping, input files must meet the following criteria:
1.  **File Type:** Binary Lesion Mask (`.nii.gz`), where 1=Lesion, 0=Background.
2.  **Resolution:** Must be resampled to **1mm isotropic resolution** (1x1x1 mm).
3.  **Registration:** The mask must be registered to the same space as the atlases (typically MNI152 standard space).
    * *Note: Do not use raw patient scans or masks in native patient space without registration.*

## Method
The pipeline loads a pre-processed, registered binary lesion mask and aligns it against standard atlas label files. It calculates the intersection of lesion voxels with specific anatomical regions and filters results based on a configurable significance threshold (default: 0.5% overlap).

## Tech Stack
* **Language:** Python 3.x
* **Libraries:** `nibabel` (Neuroimaging), `numpy` (Numerical computing), `pandas` (Data structuring).

## Usage
Update the file paths in the configuration section of the script and run:

```python
python atlas-mapping.py
