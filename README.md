# Heart Disease Detection using Machine Learning

## Overview

This project implements a machine learning pipeline for detecting the presence of heart disease using patient clinical data. The implementation includes data loading, preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and disease detection using Python and Scikit-learn.

## Dataset

The project uses a heart disease dataset containing clinical and demographic attributes, including:

- Age
- Sex
- Chest Pain Type (`cp`)
- Resting Blood Pressure (`trestbps`)
- Serum Cholesterol (`chol`)
- Fasting Blood Sugar (`fbs`)
- Resting Electrocardiographic Results (`restecg`)
- Maximum Heart Rate Achieved (`thalach`)
- Exercise-Induced Angina (`exang`)
- ST Depression (`oldpeak`)
- Slope of Peak Exercise ST Segment (`slope`)
- Number of Major Vessels (`ca`)
- Thalassemia (`thal`)

**Target Variable**

- `0` – Absence of Heart Disease
- `1` – Presence of Heart Disease

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Workflow

1. Import required libraries
2. Load the dataset
3. Perform data preprocessing
4. Conduct exploratory data analysis (EDA)
5. Split the dataset into training and testing sets
6. Train the machine learning model
7. Evaluate model performance
8. Detect the presence of heart disease

## Project Structure

```text
Heart-Disease-Detection/
│
├── Heart_Disease_Detection.ipynb
├── heart.csv
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/Heart-Disease-Detection.git
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Heart_Disease_Detection.ipynb` and execute all notebook cells.

## Dependencies

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

## Future Enhancements

- Compare multiple classification algorithms.
- Perform hyperparameter optimization.
- Improve feature engineering.
- Deploy the model using Streamlit or Flask.
- Add model persistence for inference.
