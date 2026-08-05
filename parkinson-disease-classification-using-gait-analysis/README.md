# Parkinson's Disease Classification Using Gait Analysis

An end-to-end machine learning project for Parkinson's disease classification using gait analysis.

------------------------------------------------------------
PROJECT OVERVIEW
------------------------------------------------------------

Parkinson's disease is a progressive neurological disorder that affects movement and gait. Early diagnosis remains challenging, especially in healthcare settings with limited access to specialized neurological assessments.

This project investigates the use of machine learning techniques to classify Parkinson's disease using gait-related measurements. The project follows a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature selection, model training, model evaluation, and cross-validation.

------------------------------------------------------------
KEY HIGHLIGHTS
------------------------------------------------------------

• Machine Learning-based Parkinson's Disease Classification
• Dataset of 166 participants
    - 93 Parkinson's Disease patients
    - 73 Healthy Controls
• Comprehensive data preprocessing
• Exploratory Data Analysis (EDA)
• Feature selection with data leakage prevention
• Comparison of four Machine Learning models
• 5-Fold Stratified Cross Validation
• 94.1% Accuracy
• 95.2% Recall

------------------------------------------------------------
PROJECT WORKFLOW
------------------------------------------------------------

Dataset
    |
    v
Data Cleaning
    |
    v
Exploratory Data Analysis
    |
    v
Feature Selection
    |
    v
Train/Test Split
    |
    v
Feature Scaling
    |
    v
Model Training
    |
    v
Model Evaluation
    |
    v
Cross Validation
    |
    v
Best Model Selection

------------------------------------------------------------
DATASET
------------------------------------------------------------

The dataset contains gait measurements collected from 166 participants.

Healthy Controls: 73
Parkinson's Disease Patients: 93

Selected Features

• TUAG (Timed Up and Go Test)
• Speed_01 (Walking Speed)

Clinical variables such as UPDRS, UPDRSM, and HoehnYahr were excluded to prevent data leakage and ensure that the models relied only on gait-related characteristics.

------------------------------------------------------------
DATA PREPROCESSING
------------------------------------------------------------

The preprocessing pipeline includes:

• Missing value handling
• Duplicate checking
• Height unit correction
• Range validation
• Feature selection
• Feature scaling using StandardScaler (when required)

------------------------------------------------------------
MACHINE LEARNING MODELS
------------------------------------------------------------

• Logistic Regression
• Random Forest Classifier
• Support Vector Machine (SVM)
• K-Nearest Neighbors (KNN)

------------------------------------------------------------
EVALUATION METRICS
------------------------------------------------------------

• Accuracy
• Precision
• Recall
• F1-Score
• Confusion Matrix
• 5-Fold Stratified Cross Validation

Recall was selected as a primary evaluation metric because correctly identifying Parkinson's patients is critical in healthcare applications and helps minimize false negatives.

------------------------------------------------------------
RESULTS
------------------------------------------------------------

Logistic Regression
Accuracy : 88.2%
Recall   : 89.5%

Random Forest
Accuracy : 94.1%
Recall   : 94.7%

Support Vector Machine (SVM)
Accuracy : 94.1%
Recall   : 95.2%

K-Nearest Neighbors (KNN)
Accuracy : 94.1%
Recall   : 94.7%

The comparative evaluation demonstrates that machine learning models can accurately classify Parkinson's disease using only gait-related measurements.

------------------------------------------------------------
TECHNOLOGIES USED
------------------------------------------------------------

• Python
• Google Colab
• Pandas
• NumPy
• Scikit-learn
• Matplotlib
• Seaborn
• SciPy
• Joblib

------------------------------------------------------------
REPOSITORY STRUCTURE
------------------------------------------------------------

parkinson-disease-classification-using-gait-analysis/
│
├── data/
│   └── demographics.xlsx
│
├── notebook/
│   └── parkinsons_classification.ipynb
│
├── models/
│   ├── best_model.pkl
│   ├── scaler.pkl
│   └── feature_names.pkl
│
├── images/
│   ├── confusion_matrix_SVM.jpg
│   ├── logistic_regression_without_scaling.jpg
│   └── data_leakage_explanation.jpg
│
├── report/
│   └── Parkinson_Disease_Classification_Report.pdf
│
├── README.md
├── requirements.txt
└── LICENSE

------------------------------------------------------------
INSTALLATION
------------------------------------------------------------

1. Clone the repository

git clone https://github.com/<your-username>/parkinson-disease-classification-using-gait-analysis.git

2. Navigate to the project folder

cd parkinson-disease-classification-using-gait-analysis

3. Install the required libraries

pip install -r requirements.txt

4. Launch Jupyter Notebook

jupyter notebook

5. Open

parkinsons_classification.ipynb

------------------------------------------------------------
FUTURE IMPROVEMENTS
------------------------------------------------------------

• Evaluate the models using larger and more diverse datasets.
• Investigate additional gait-related features.
• Explore deep learning methods for Parkinson's disease classification.
• Validate the models using external clinical datasets.

------------------------------------------------------------
DISCLAIMER
------------------------------------------------------------

This project was developed for educational and research purposes. The results demonstrate the potential of machine learning for Parkinson's disease classification and should not be considered a substitute for professional medical diagnosis.

------------------------------------------------------------
AUTHOR
------------------------------------------------------------

Joshua Andema
Biomedical Engineering Graduate
Cyprus International University

------------------------------------------------------------
LICENSE
------------------------------------------------------------

MIT License