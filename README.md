# IDRiD Multi-task Pipeline (DR + DME)

## Project Overview
This project implements a multi-task learning pipeline for the detection and grading of Diabetic Retinopathy (DR) and Diabetic Macular Edema (DME) using the IDRiD dataset. The architecture is built around a multi-task `EfficientNet-B4` backbone with dual heads: a 5-class classification head for DR grading and a single-output head for DME risk prediction.

## Key Features & Novel Modules
- **Multi-task EfficientNet Backbone:** Utilizes `tf_efficientnet_b4_ns` as the feature extractor, followed by adaptive pooling and task-specific fully connected layers.
- **Uncertainty-Weighted Multi-task Loss:** Dynamically weights the Focal Loss (for DR) and BCE Loss (for DME) using learnable uncertainty parameters (`log_var_dr`, `log_var_dme`).
- **Balanced Batch Sampler:** Ensures each mini-batch contains roughly balanced classes to address the inherent DR class imbalance.
- **Curriculum Pretraining:** Employs a pretraining strategy that starts with a binary DR classification task before fine-tuning on the full 5-class problem.
- **Lesion-Aware Pseudo-Labels:** Generates binary masks of potential lesions using morphological operations and CLAHE to assist model attention.
- **Advanced Augmentation:** Incorporates MixUp/CutMix strategies during training.
- **Explainability:** Utilizes Grad-CAM to generate visual heatmaps, highlighting the image regions most influential to the model's predictions.
- **Inference with TTA:** Employs Test-Time Augmentation (horizontal and vertical flips) and fold ensembling for robust validation and prediction.

## Repository Structure
- `dataset.md`: Detailed description of the dataset, distributions, and preprocessing steps.
- `requirements.txt`: List of Python dependencies required to run the project.
- `dr-detection.ipynb`: The main Jupyter notebook containing the full pipeline from EDA, preprocessing, model definition, training, to Grad-CAM visualization.

## Installation & Setup
1. Clone the repository and navigate to the project directory.
2. Create a virtual environment and install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Ensure the IDRiD dataset is placed in the expected directory structure (e.g., `/kaggle/input/idrid-dataset/` or update `DATA_ROOT` in the notebook).

## Usage
Run the `dr-detection.ipynb` notebook to execute the pipeline:
1. **Data Loading & EDA:** Visualizes class distributions and sample images.
2. **Model Training:** Orchestrates the multi-task training loop with mixed precision and logging.
3. **Inference:** Generates TTA predictions and evaluates performance metrics (Accuracy, F1-Score, AUC).
4. **Explainability:** Outputs Grad-CAM heatmaps for interpreting model predictions.
