# Machine Learning Laboratory Assignment

**Roll Number:** 26901354  
**Programme:** M.Tech Artificial Intelligence  
**Institution:** Dr. B. R. Ambedkar National Institute of Technology, Jalandhar

## Project Overview

This repository contains the implementation of three Machine Learning laboratory assignments using Python and Google Colab.

The assignments cover clustering, classification, data preprocessing, exploratory data analysis, feature engineering, dimensionality reduction, and model evaluation.

## Assignments

### 1. Easy – Glass Classification Dataset

- **Dataset:** Glass Identification Dataset
- **Algorithm:** K-Means Clustering
- **Number of Clusters:** 3
- **Selected Features:** RI, Na, Mg, Ca
- **Preprocessing:** Missing-value handling and standardization
- **Evaluation:** Inertia and Silhouette Score
- **Visualization:** Two-dimensional cluster visualization

### 2. Moderate – Heart Disease Dataset

- **Dataset:** Heart Disease Dataset
- **Algorithm:** K-Nearest Neighbours (KNN)
- **Experiments:**
  - Comparison of scaled and unscaled features
  - Feature engineering using `oldpeak × thalach`
  - Selection of the best value of K from 3, 5, and 9
- **Evaluation:** Confusion Matrix, Accuracy, Precision, Recall, F1-score, and ROC-AUC

### 3. Hard – Red Wine Quality Dataset

- **Dataset:** Red Wine Quality Dataset
- **Algorithm:** Linear Support Vector Machine (SVM)
- **Experiments:**
  - SVM using all standardized chemical features
  - SVM using PCA with 95% explained variance
  - Hyperparameter tuning of C using cross-validation
- **Evaluation:** Confusion Matrix, Accuracy, Precision, Recall, F1-score, and ROC-AUC

## Repository Structure

```text
26901354/
│
├── data/
│   ├── glass.csv
│   ├── heart.csv
│   └── winequality-red.csv
│
├── easy.ipynb
├── moderate.ipynb
├── hard.ipynb
├── README.md
└── requirements.txt

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## How to Run

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the required `.ipynb` notebook.
3. Upload the corresponding dataset CSV file when prompted.
4. Execute the notebook cells sequentially.
5. Review the generated outputs, visualizations, and evaluation metrics.

## Datasets

The datasets used in this assignment are available from Kaggle:

- [Glass Identification Dataset](https://www.kaggle.com/datasets/uciml/glass)
- [Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset)
- [Red Wine Quality Dataset](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009)

**Note:** Dataset CSV files are not included in this repository. They must be downloaded separately from the provided sources.

## Evaluation

The experiments use appropriate evaluation methods for clustering and classification. Classification models are evaluated using an 80:20 train-test split with `random_state=42`, and cross-validation is used for model selection where required.
