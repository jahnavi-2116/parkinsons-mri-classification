# Parkinson's Disease Classification from Brain MRI

M.S. capstone project, CIS 691 Medical and Bioinformatics Capstone, Grand Valley State University. Advisor: Dr. Suhila Sawesi.

## Problem
Parkinson's disease is often diagnosed late, and clinical misdiagnosis rates in early stages are high. This project tests whether deep learning on structural MRI can separate Parkinson's patients from healthy controls, and which brain regions the models rely on.

## Data
Public "Neurodegenerative Diseases" MRI dataset from Kaggle, downloaded in the notebook with `kagglehub`. It includes Parkinson's, Alzheimer's and healthy control images.

## Approach
1. **Preprocessing:** organized the images into binary (Parkinson's vs. normal) and multi-class (Parkinson's vs. normal vs. Alzheimer's) sets, resized and normalized them, and used augmentation (rotation, shear, brightness) to balance classes.
2. **Models:** a custom CNN, and VGG16 transfer learning with a new classification head, in TensorFlow/Keras.
3. **Evaluation:** accuracy, precision, recall, F1, AUC and confusion matrices on a held-out test set.
4. **Explainability:** Grad-CAM heatmaps to show which regions drive each prediction.

## Results
- The project report records 99.8% accuracy, 99.6% precision and 100% recall for the custom CNN on the test set, with the split done at the subject level.
- The VGG16 run in the notebook reaches near-perfect accuracy on 1,019 test images.
- Grad-CAM highlighted the basal ganglia, substantia nigra and striatum as the most discriminative regions.

## Limitations
Scores this high on one public dataset should be checked on an independent dataset before drawing clinical conclusions. Next steps would be external validation and cross-validation by patient.

## Files
- `notebooks/parkinsons_mri_classification.ipynb`: full pipeline
- `reports/Parkinsons_Project_Report.pdf`: final report
- `reports/Parkinsons_Project_Proposal.pdf`: proposal

## Tools
Python, TensorFlow/Keras, VGG16, Grad-CAM, NumPy, Pandas, Matplotlib, Seaborn, scikit-learn, Google Colab
