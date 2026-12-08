<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:2563EB,100:8B5CF6&height=200&section=header&text=Face%20Classification&fontSize=40&fontColor=FFFFFF&desc=Machine%20Learning%20%7C%20LDA%20vs.%20SVM&descSize=17&descAlignY=65"/>

# Face Image Classification: LDA vs. SVM

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-2563EB?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

![Accuracy](https://img.shields.io/badge/Test%20accuracy-94%25-047857?style=flat)
![F1](https://img.shields.io/badge/Macro%20F1-93.9%25-2563EB?style=flat)
![Classes](https://img.shields.io/badge/Subject%20classes-40-7C3AED?style=flat)

</div>

## Project Overview

This project investigates the classification performance
of Linear Discriminant Analysis (LDA) and Support Vector
Machines (SVM) using the Olivetti Faces dataset.

The objective is to compare traditional machine learning
approaches on a high-dimensional, multiclass image
classification problem.

The project incorporates dimensionality reduction,
hyperparameter optimization, stratified cross-validation,
and detailed classification error analysis.

## Dataset

| Parameter | Description |
|---|---|
| Dataset | Olivetti Faces |
| Total images | 400 |
| Subject classes | 40 |
| Image dimensions | 64 × 64 |
| Features per image | 4,096 |
| Training images | 200 |
| Testing images | 200 |
| Training images per class | 5 |
| Testing images per class | 5 |

## Methodology

### Linear Discriminant Analysis

- Implemented LDA on raw pixel features.
- Evaluated PCA followed by LDA (Fisherfaces).
- Compared 20, 40, 80 and 120 principal components.
- Visualized two-dimensional discriminant projections.

### Support Vector Machines

- Evaluated linear and radial basis function kernels.
- Optimized regularization and kernel parameters.
- Compared multiple hyperparameter configurations.

### Model Selection

- Five-fold stratified cross-validation.
- GridSearchCV hyperparameter optimization.
- Macro F1 as the model selection criterion.
- Hyperparameter selection restricted to training data.
- Final evaluation on a separate held-out test set.

## Experimental Results

| Model | Validation F1 | Test Accuracy | Test Macro F1 | Errors |
|---|---:|---:|---:|---:|
| PCA (80) + LDA | **0.933** | **94.0%** | **0.939** | **12** |
| Linear SVM | 0.923 | 90.5% | 0.901 | 19 |

## Key Findings

- PCA + LDA achieved 94% classification accuracy.
- LDA outperformed SVM by 3.8 percentage points
  in macro F1.
- LDA produced 36.8% fewer classification errors
  than SVM under the tested conditions.
- Reducing 4,096 pixel features to 80 principal
  components reduced feature dimensionality by 98.05%.
- Dimensionality reduction improved LDA performance
  relative to its raw-pixel configuration in
  cross-validation.
- Excessive PCA dimensionality produced a substantial
  decline in validation performance.

## Visualizations

The notebook includes code for generating:

- Two-dimensional LDA projections.
- Training and testing feature distributions.
- Classification confusion matrices.
- Comparative classification error analysis.
- Visualizations of frequently confused subject classes.

## Technical Concepts

- Supervised Machine Learning
- Multiclass Classification
- Principal Component Analysis
- Linear Discriminant Analysis
- Support Vector Machines
- Hyperparameter Optimization
- Stratified Cross-Validation
- Feature Extraction
- Dimensionality Reduction
- Model Generalization
- Classification Error Analysis

## How to Run

1. Clone or download this repository.
2. Install the required Python packages:

       pip install numpy matplotlib scikit-learn notebook

3. Open `lda_svm_face_classification.ipynb`
   in Jupyter Notebook or Google Colab.
4. Run the notebook cells sequentially.

Internet access may be required for the initial
dataset download.

## Limitations and Future Work

- Evaluate alternative training and testing splits.
- Compare additional classification algorithms.
- Investigate equivalent PCA preprocessing for SVM.
- Evaluate performance across larger datasets.
- Investigate robustness to lighting and pose variation.
- Report variability across multiple experimental splits.

This experiment evaluates closed-set classification
on a small benchmark dataset and does not establish
suitability for real-world biometric deployment.

## Academic Context

Completed as part of graduate-level Artificial
Intelligence coursework at the University of South Florida.

The initial dataset preparation scaffold was provided
as starter code. My contributions include classifier
implementation, dimensionality reduction, hyperparameter
optimization, performance evaluation and experimental
analysis.

## Author

**Noah Aghedo**

M.S. Artificial Intelligence | University of South Florida

[LinkedIn](https://www.linkedin.com/in/noahaghedo)

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:2563EB,100:8B5CF6&height=100&section=footer"/>
