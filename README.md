# Heart Stroke Prediction

This repository contains an end-to-end machine learning project for predicting the likelihood of heart stroke based on various health-related features. The project includes data exploration, preprocessing, feature engineering, model training, and evaluation.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
- [Feature Engineering and Model Training](#feature-engineering-and-model-training)
- [Results](#results)
- [License](#license)

---

## Problem Statement

The goal of this project is to predict the chances of a person having a stroke based on features such as age, gender, average glucose level, smoking status, body mass index (BMI), work type, and residence type. The dataset used for this project is sourced from Kaggle.

---

## Dataset

The dataset used in this project is `healthcaredataset.csv`, which contains the following features:

- **id**: Unique identifier for each person.
- **gender**: Gender of the person.
- **age**: Age of the person.
- **hypertension**: Whether the person has hypertension (1: Yes, 0: No).
- **heart_disease**: Whether the person has heart disease (1: Yes, 0: No).
- **ever_married**: Marital status of the person.
- **work_type**: Type of work the person does.
- **Residence_type**: Type of residence (Urban/Rural).
- **avg_glucose_level**: Average glucose level in the blood.
- **bmi**: Body mass index.
- **smoking_status**: Smoking status of the person.
- **stroke**: Target variable (1: Stroke, 0: No Stroke).

---

## Project Structure

├── 1._EDA_Heart_Stroke_Prediction.ipynb # Exploratory Data Analysis
├── 2._Feature_Engineering__Model_Heart_Stroke_Prediction.ipynb # Feature Engineering and Model Training
├── data/
│ └── healthcaredataset.csv # Dataset
├── stroke/
│ ├── Lib/ # Python standard library
│ ├── include/ # C header files
│ ├── Scripts/ # Python scripts
│ └── ... # Other environment files
├── requirements.txt # Python dependencies
├── LICENSE # License file
└── README.md # Project documentation


---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/heart-stroke-prediction.git
   cd heart-stroke-prediction

2. python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

3. pip install -r requirements.txt

Usage
Exploratory Data Analysis:
Open and run the notebook 1._EDA_Heart_Stroke_Prediction.ipynb to explore the dataset and gain insights.

Feature Engineering and Model Training:
Open and run the notebook 2._Feature_Engineering__Model_Heart_Stroke_Prediction.ipynb to preprocess the data, handle imbalanced datasets, and train machine learning models.

Dataset:
Ensure the dataset healthcaredataset.csv is placed in the data/ directory.

Exploratory Data Analysis (EDA)
Key Insights:
The dataset contains missing values in the bmi column.
The target variable stroke is highly imbalanced, with a majority of samples belonging to the "No Stroke" class.
Features such as age, avg_glucose_level, and bmi show significant influence on the likelihood of stroke.
Features like gender and Residence_type have little to no correlation with the target variable.
Visualizations:
Age: Older individuals have a higher likelihood of stroke.
BMI: Obese and overweight individuals are more prone to strokes.
Hypertension and Heart Disease: Individuals with these conditions have a significantly higher chance of stroke.
Smoking Status: Former smokers show a higher likelihood of stroke compared to current smokers or non-smokers.
Feature Engineering and Model Training
Steps:
Data Cleaning:

Handled missing values in the bmi column using median imputation.
Removed irrelevant features like id.
Feature Engineering:

One-hot encoding for categorical variables.
Standard scaling for numerical features.
Power transformation for skewed features like avg_glucose_level.
Handling Imbalanced Data:

Used SMOTE-ENN (Synthetic Minority Oversampling Technique + Edited Nearest Neighbors) to balance the dataset.
Model Training:

Trained multiple classification models, including:
Random Forest
XGBoost
CatBoost
K-Nearest Neighbors (KNN)
Performed hyperparameter tuning using RandomizedSearchCV.
Evaluation:

Evaluated models using metrics like accuracy, F1-score, precision, recall, and ROC-AUC.

Results

1)The best-performing model is CatBoost Classifier, achieving an accuracy of 98.54%.
2)The model was evaluated using metrics such as accuracy, F1-score, precision, recall, and ROC-AUC.
#)ROC Curve:
CatBoost Classifier had the highest AUC score, indicating its superior performance.





