# 🧠 Brain Tumor Classification using MobileNetV2 + SVM

**Author:** Shivam Naik  
**Roll No:** 16014223074  

---

## 📌 Introduction
Accurate brain tumor classification from MRI scans can assist clinicians with early diagnosis and improve patient outcomes.  
This project reproduces and improves upon the results of the paper:  
> **"Malignant vs Benign Tumor Classification in Brain MRI Using MobileNetV2-SVM" (Brainsci-14-01178, 2024)**  

The core objective is to enhance binary benign/malignant classification performance by combining **deep feature extraction** and **supervised learning** (SVM), alongside robust preprocessing and hyperparameter tuning.

---

## 🧪 Methodology
- **Feature Extraction:** Fine-tuned **MobileNetV2** (last 20 layers trainable) on RGB MRI images (224×224).  
- **Classification:** Support Vector Machine (SVM) optimized for `C`, `gamma`, and `kernel` using **GridSearchCV**.  
- **Improvements:** Fine-tuning, hyperparameter optimization, and strong data augmentation for better generalization.

---

## 📊 Dataset
- **Source:** Public **Kaggle MRI Brain Tumor Dataset** (4 classes: *glioma, meningioma, pituitary tumor, no tumor*).  
- **Structure:** Separate folders by tumor type for training and testing.  
- **Binary Mapping:**  
  - `Benign` → *No Tumor*  
  - `Malignant` → *Glioma, Meningioma, Pituitary Tumor*

---

## 🧾 Features
| Feature Type | Description |
|---------------|-------------|
| **Input** | MRI brain scans (224×224), normalized, augmented |
| **Label** | Binary (0 = Benign, 1 = Malignant) |
| **Augmentations** | Scaling, flipping, normalization |
| **Purpose** | Improve generalization and robustness |

---

## 🧼 Data Preprocessing
1. Normalize pixel values to range (0–1).  
2. Encode class labels (`0` = benign, `1` = malignant).  
3. Apply stratified train-test split for balanced and reproducible evaluation.  

---

## 🧠 Models Implemented

| Model | Description |
|--------|-------------|
| **MobileNetV2 + SVM** | Baseline: Deep features extracted and classified by SVM |
| **Fine-tuned MobileNetV2 + SVM** | Partial unfreezing of last 20 layers for improved learning |
| **+ Data Augmentation & Hyperopt** | Optimized pipeline with realistic, clinically relevant tuning |

**SVM Optimization:**  
- GridSearchCV tuned `kernel`, `C`, and `gamma` parameters.  
- Metrics include **ROC curves**, **confusion matrices**, and **classification reports**.

---

## 📈 Results

| Experiment | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|-------------|-----------|------------|----------|-----------|----------|
| **Baseline** | ~99% | ~98% | ~99% | ~99% | ≈ 1 |
| **Improved / Fine-tuned** | Higher | Higher | Higher | Higher | ≈ 1 |

✅ Misclassifications — especially between *glioma* and *meningioma* — were significantly reduced in the improved pipeline.

---

## 📊 Feature Importance
Lesion/region relevance and the impact of fine-tuning are visualized via:
- **ROC Curves**
- **Confusion Matrices**
- **Precision–Recall Reports**

---

## 🧠 Challenges & Learnings
- Extensive **data augmentation** and correct **label assignment** were critical for stable training.  
- **Stratified splits** enhanced model reproducibility.  
- **Joint tuning** of MobileNetV2 and SVM parameters yielded measurable, clinically relevant gains.

---

## 🔧 Getting Started

1. **Dataset Structure**
   - Ensure Kaggle dataset folders are organized as:  
     ```
     /Training/
        ├── glioma
        ├── meningioma
        ├── pituitary
        └── no_tumor
     /Testing/
        ├── glioma
        ├── meningioma
        ├── pituitary
        └── no_tumor
     ```

2. **Setup**
   ```bash
   git clone https://github.com/Shivam-0205/ML-Mini-Project.git
   cd ML-Mini-Project
   pip install -r requirements.txt


3. **Run Notebook**  
Open and execute the notebook to reproduce or extend the experiments:  
`ML_Exp_8.ipynb`

---

🧩 **Future Work**
- Extend to multi-class tumor classification.
- Integrate Grad-CAM for visual explainability.
- Explore Vision Transformers (ViT) for performance comparison.

🧑‍💻 **Acknowledgments**
- Kaggle Brain MRI Dataset contributors.
- Brainsci (2024) research authors for their foundational work.
