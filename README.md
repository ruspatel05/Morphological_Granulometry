# Morphological Granulometry Tutorial

## Overview

This tutorial introduces morphological granulometry, an image-processing technique used to estimate the distribution of structural sizes in an image. Using morphological opening with disk-shaped structuring elements of increasing radii, we analyze how much foreground area remains at each scale. The tutorial starts with a synthetic example containing circles of known sizes, followed by a real microscopy image. Students complete three coding tasks involving morphological opening, the granulometric curve, and the pattern spectrum to identify dominant structural scales.

## Required Packages

- Python 3
- NumPy (`numpy`)
- Matplotlib (`matplotlib`)
- Pillow (`PIL`, installed as `pillow`)
- scikit-image (`scikit-image`)
- Jupyter Notebook or Google Colab

No GPU is required. In a local Python environment, install the packages with:

```bash
pip install numpy matplotlib pillow scikit-image notebook
```

## How to Run the Notebook

1. Open `morphological_granulometry_solution (1).ipynb` in Google Colab or Jupyter Notebook. For student practice, use the corresponding student notebook with the TODO solutions removed.
2. Make sure the supplied microscopy image, `images.jpg`, is available. In Google Colab, upload it to the **Files** sidebar so its path is `/content/images.jpg`.
3. Run the cells in order, starting with the setup and imports.
4. Follow the guided synthetic-circle example and the microscopy preprocessing section, which uses Otsu's thresholding to create a binary particle mask.
5. Complete the three TODO exercises and run their self-checks.
6. Examine the granulometric curve and pattern spectrum to see how foreground structures change at different disk radii.

If running locally in Jupyter Notebook, change the notebook's `image_path` variable from `/content/images.jpg` to the local location of `images.jpg` (for example, `images.jpg` if it is next to the notebook).

## Tutorial Exercises

- **TODO 1:** Apply morphological opening using a disk-shaped structuring element.
- **TODO 2:** Calculate remaining foreground area at different radii and construct the granulometric curve.
- **TODO 3:** Identify the dominant structural scale from the pattern spectrum.

## Learning Outcomes

By the end of the tutorial, students should be able to use morphological opening to analyze structural sizes, interpret granulometric curves and pattern spectra, and recognize how segmentation and structuring-element selection can affect the measurements.
