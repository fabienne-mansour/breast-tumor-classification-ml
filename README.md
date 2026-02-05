# Project 1 — Breast Tumor Classification (Benign vs Malignant)

## Overview
This project builds a binary classification model to predict whether a breast tumor is **malignant (1)** or **benign (0)** using structured clinical features. The goal is to demonstrate an end-to-end medical ML workflow: data checks, baseline modeling, evaluation with clinically relevant metrics, preprocessing (scaling), and threshold optimization.

## Clinical Relevance
In oncology, **false negatives** are high-risk errors because a missed malignant case may delay diagnosis and treatment. For that reason, evaluation focuses not only on accuracy, but also on **sensitivity/recall**, **ROC–AUC**, and **confusion matrix** analysis with attention to minimizing false negatives.

## Dataset
- Source file used in this repo: `breast_cancer_wisconsin.csv`
- Target column: `diagnosis`  
  - `B` (Benign) → 0  
  - `M` (Malignant) → 1  
- Non-predictive identifiers (e.g., `id`) are excluded from features.
- An accidental CSV index column (e.g., `Unnamed: ...`) is removed if present.

## Methods
1. **EDA & quality checks**: dataset shape, class distribution, missingness, and duplicates.
2. **Baseline model**: Logistic Regression (unscaled features).
3. **Feature scaling**: StandardScaler applied to improve optimization and ensure features contribute comparably.
4. **Evaluation**: accuracy, confusion matrix, sensitivity, specificity, precision, ROC curve, and AUC.
5. **Threshold optimization**: evaluate thresholds below 0.5 to reduce false negatives in a clinically meaningful way.

## Results

### Baseline Logistic Regression (Unscaled)
- Accuracy: **0.9386**
- ROC–AUC: **0.9924**
- Confusion Matrix: `[[TN, FP], [FN, TP]] = [[71, 1], [6, 36]]`

Key note: despite strong discrimination (high AUC), the default decision threshold still results in missed malignant cases.

### Logistic Regression (Scaled with StandardScaler)
- Accuracy: **0.9649**
- ROC–AUC: **0.9960**
- Confusion Matrix: `[[71, 1], [3, 39]]`

Scaling improved performance and reduced false negatives while maintaining a low false positive rate.

## Threshold Optimization (Clinical Decision Policy)
Although ROC–AUC is very high, clinical performance depends on the chosen decision threshold (default is 0.5). Lowering the threshold increased sensitivity and reduced false negatives.

Using the scaled model:
- Threshold **0.5** → Confusion Matrix `[[71, 1], [3, 39]]`
- Threshold **0.4** → Confusion Matrix `[[71, 1], [2, 40]]`
- Threshold **0.3** → Confusion Matrix `[[71, 1], [1, 41]]`  ✅ clinically preferable trade-off
- Threshold **0.2** → Confusion Matrix `[[68, 4], [1, 41]]` (FN remains low but FP increases)

A threshold of **0.3** reduced false negatives to **1** while keeping false positives low (**1**), which is often a clinically preferable trade-off in oncology.

## Limitations & Next Steps
- This is a single-dataset exercise; clinical deployment would require external validation and careful governance.
- Threshold selection should be aligned with clinical workflow, prevalence, and downstream costs.
- Future improvements could include calibration, cross-validation, and comparison with alternative models.

## How to Run
1. Open the notebook: `Project_1.ipynb`
2. Ensure dependencies are installed:
   - pandas, numpy, matplotlib, scikit-learn
3. Run cells top-to-bottom to reproduce results.
