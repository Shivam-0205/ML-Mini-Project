ML-Mini-Project: Brain Tumor Classification with MobileNetV2 & SVM
Overview:
This project implements hybrid feature extraction and classification for brain tumor MRI scans. Features are extracted using MobileNetV2 and classified using Support Vector Machine (SVM), inspired by the approach in Brain Sci. 2024, 14, 1178.

Dataset
Kaggle Brain Tumor MRI Dataset with folders for glioma, meningioma, pituitary, and notumor, split into Training and Testing sets.

Steps
1. Loads and preprocesses MRI image data.
2. Extracts CNN features with MobileNetV2.
3. Trains and tunes an SVM classifier.
4. Evaluates accuracy, confusion matrix, and ROC curve.

Results
Model	                           Accuracy (%)	      ROC AUC (%)
Paper (4-classes)	                85–97	            97–100
This Project	                    99.7	               100
Binary accuracy is higher since tumor subclasses are merged for simplified classification.
