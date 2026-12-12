# Breast Tumour Classification (Benign vs Malignant)

## Overview
This project builds a binary classification model to predict whether a breast tumour is **malignant (1)** or **benign (0)** using structured cell-nuclei features. The objective is to demonstrate an end-to-end medical machine learning workflow, including data validation, baseline modelling, evaluation with clinically relevant metrics, preprocessing (scaling), and threshold exploration.

**Tools:** Python, pandas, NumPy, scikit-learn, Matplotlib, Jupyter Notebook.

## Table of Contents

- [Overview](#overview)
- [Project Objective](#project-objective)
- [Problem Framing](#problem-framing)
- [Dataset](#dataset)
- [Methods](#methods)
- [Modelling Approach](#modelling-approach)
- [Evaluation Strategy](#evaluation-strategy)
- [Threshold Exploration](#threshold-exploration)
- [Results](#results)
- [Key Findings](#key-findings)
- [Limitations](#limitations)
- [Clinical Perspective](#clinical-perspective)
- [References](#references)
- [Repository Structure](#repository-structure)

## Project Objective

From a clinical perspective, particular attention is given to **false negatives**, as misclassifying a malignant tumour as benign may delay diagnosis and negatively impact patient outcomes. For this reason, evaluation focuses not only on accuracy, but also on **sensitivity/recall**, **ROC–AUC**, and **confusion matrix** analysis, with emphasis on minimising false negatives.

## Problem Framing
The task is formulated as a supervised binary classification problem. Logistic Regression is used as an interpretable probabilistic baseline for binary classification. While more complex models may achieve higher performance, an interpretable baseline allows clear analysis of model behaviour, error types and clinical trade-offs before introducing additional complexity.

## Dataset
The dataset used in this project is the **Breast Cancer Wisconsin (Diagnostic)** dataset, sourced from the UCI Machine Learning Repository. Each row represents a tumour sample described by numeric features computed from digitised images of fine needle aspirates.

- Target variable: `diagnosis`  
  - `B` (Benign) → 0  
  - `M` (Malignant) → 1  
- Non-predictive identifiers (e.g., patient ID) are excluded from the feature set.
- The dataset contains numeric features derived from cell nuclei, making it suitable for baseline binary classification modelling.

**Dataset source:**  
https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)

**Dataset attribution and licence**

Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993).
*Breast Cancer Wisconsin (Diagnostic)* [Dataset].
UCI Machine Learning Repository.
https://doi.org/10.24432/C5DW2B

The original dataset is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

The copyright statement for this repository applies to my original code, figures and written content, not to the underlying third-party dataset.

## Methods
The analysis follows a structured machine learning workflow:

1. Data loading and initial validation
2. Feature/target separation and sanity checks
3. Baseline model training using Logistic Regression
4. Model evaluation with clinically relevant metrics
5. Feature scaling and model re-training
6. Threshold exploration to assess false-negative trade-offs

## Modelling Approach
A Logistic Regression classifier was used as the baseline model because it provides an interpretable and well-established approach to binary classification.

The dataset was split into training and test sets to evaluate generalisation performance. The baseline model was trained on raw feature values to establish a reference point before introducing preprocessing steps such as feature scaling.

Model convergence was ensured by increasing the maximum number of iterations (`max_iter`) to avoid premature stopping during optimisation.

## Evaluation Strategy
Model performance was evaluated using multiple metrics to reflect clinical priorities:

- **Accuracy** to measure overall correctness
- **Confusion Matrix** to analyse error types
- **Sensitivity (Recall)** to assess the model’s ability to correctly identify malignant tumours
- **ROC–AUC** to evaluate discriminative ability across classification thresholds

Particular emphasis was placed on minimising **false negatives**, as these represent malignant tumours incorrectly classified as benign and pose the greatest clinical risk.

## Threshold Exploration
While a default classification threshold of 0.5 is commonly used, it may not be optimal for clinical decision-making.
Multiple thresholds were evaluated to assess the trade-off between false negatives and false positives.

Lowering the threshold allowed the model to identify additional malignant cases at the cost of a small increase in false positives. A threshold of 0.3 provided a useful trade-off in this experiment, reducing false negatives to one while maintaining a low false positive rate.

## Results

The scaled Logistic Regression model achieved 96.5% accuracy and a ROC-AUC of 0.996 on the test set using the default classification threshold of 0.5, with 3 false negatives and 1 false positive.

Exploratory threshold adjustment showed that lowering the threshold to 0.3 reduced false negatives to 1 while maintaining 1 false positive, corresponding to 98.2% accuracy on the same test set.

Because thresholds were explored using the test set, these results should be considered exploratory rather than an unbiased evaluation of a preselected threshold.

## Key Findings
- Feature scaling improved model performance and reduced false negatives.
- Threshold adjustment had a greater impact on reducing false negatives than feature scaling alone.
- Even with a high ROC–AUC, default thresholds may not be appropriate for clinical use.
- Careful evaluation of false negatives is essential when applying ML models in medical contexts.

## Limitations
- The dataset is relatively small and may not represent real-world population diversity.
- The model was trained on structured features only and does not incorporate imaging or genomic data.
- Logistic Regression assumes linear decision boundaries, which may limit performance on more complex patterns.
- Thresholds were explored using the test data, so future work should use a separate validation set for threshold selection before final testing.
- Probability calibration was not formally assessed, so the model’s predicted probabilities should not be interpreted as validated clinical risk estimates.
- This project demonstrates methodology rather than a deployable clinical system.

## Clinical Perspective

The importance of sensitivity and reducing false negatives also applies to real-world breast cancer screening.

The **Mammography Screening with Artificial Intelligence (MASAI)** trial evaluated AI-supported mammography screening in more than 100,000 women within the Swedish screening programme. The AI system was used to support radiologists during screening rather than replace them.

The trial found that AI-supported screening achieved higher sensitivity than standard double reading (**80.5% vs 73.8%**) while maintaining the same specificity (**98.5%**). It also showed a non-inferior interval cancer rate, meaning that AI-supported screening did not show a higher interval cancer rate than standard screening.

This connects directly with the main idea explored in this project. While this model uses structured cell-nuclei features for binary classification, MASAI shows how **sensitivity, missed cancers, false positives, and clinical workflow** become important when AI is tested in real screening programmes.

## References

### Clinical AI

- Gommers, J., Hernström, V., Josefsson, V., et al. (2026).  
  *Interval cancer, sensitivity, and specificity comparing AI-supported mammography screening with standard double reading without AI in the MASAI study: a randomised, controlled, non-inferiority, single-blinded, population-based, screening-accuracy trial.*  
  **The Lancet, 407**(10527), 505–514.  
  https://doi.org/10.1016/S0140-6736(25)02464-X

## Repository Structure
- [Exploratory & modelling notebook](logistic_regression_breast_tumor_classification.ipynb)
- [Dataset](breast_cancer_wisconsin.csv) 
- [Project overview and findings](https://github.com/fabienne-mansour/breast-tumor-classification-ml/blob/main/README.md)

## Disclaimer

This project was developed for educational and research purposes as part of a medical AI portfolio. The model was evaluated on a public research dataset and has not been clinically validated for diagnosis, screening or patient care.

The results should not be interpreted as medical advice or as evidence that the model is suitable for clinical decision-making.

## Copyright

© 2026 Fabienne Mansour. All rights reserved.

This repository is shared publicly for portfolio, educational and research demonstration purposes. No permission is granted to reproduce, redistribute, or create derivative works from the code, notebooks, figures, or written content without prior permission.
