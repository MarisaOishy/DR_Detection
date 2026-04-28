# IDRiD Dataset Description

## Overview
The IDRiD (Indian Diabetic Retinopathy Image Dataset) is used for the simultaneous detection and grading of Diabetic Retinopathy (DR) and Diabetic Macular Edema (DME). The dataset consists of retinal fundus images and associated diagnostic labels.

## Data Structure
- **Total Samples:** 455 images.
- **Images Directory:** `Imagenes/Imagenes/` (Images are formatted as `.jpg`).
- **Labels File:** `idrid_labels.csv` containing image IDs, DR diagnosis, and Risk of macular edema (DME).

## Label Distributions
### Diabetic Retinopathy (DR) Grades (5-class)
The dataset exhibits class imbalance across the 5 DR severity levels:
- Grade 0: 129
- Grade 1: 22
- Grade 2: 156
- Grade 3: 84
- Grade 4: 64

### Diabetic Macular Edema (DME) Risk
- Level 0: 168
- Level 1: 48
- Level 2: 239

## Preprocessing & Augmentation
To enhance image quality and focus on the region of interest, several preprocessing steps are applied:
1. **Center Crop Circle:** Extracts the circular retinal area and removes the black borders.
2. **CLAHE (Contrast Limited Adaptive Histogram Equalization):** Applied to the RGB channels to enhance the contrast of retinal structures.
3. **Lesion Candidate Mapping:** Extracts high-intensity spots using the green channel, equalization, and morphological cleaning to create a binary mask of potential lesions.
4. **Resizing:** Images are resized to 512x512 pixels.
5. **Data Augmentation:** The training pipeline utilizes horizontal/vertical flips, random rotations (15 degrees), color jittering (brightness, contrast, saturation, hue), MixUp, and CutMix.
