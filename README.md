# Heart Disease Classification Using Machine Learning

## Project Overview
This project uses supervised machine learning to classify whether a patient record indicates the presence of heart disease. It is an academic project and is **not a clinically validated diagnostic tool**.

## Dataset
- File: `heart_statlog_cleveland_hungary_final.csv`
- Records: 1190
- Columns: age, sex, chest pain type, resting bp s, cholesterol, fasting blood sugar, resting ecg, max heart rate, exercise angina, oldpeak, ST slope, target
- Target column: `target` (confirm target encoding in the notebook before interpreting predictions).

Before making this repository public, check the dataset's original source and license to confirm that redistribution is permitted. If it is not, remove the CSV and provide an authorized source link instead.

## Models
The notebook includes these classifiers:
- Decision Tree
- K-Nearest Neighbors (KNN)

## Workflow
Open the notebook to review the exact exploratory analysis, preprocessing, model training, hyperparameter tuning, and evaluation steps. The notebook is the source of truth for metrics and results.

## Repository Structure
```text
Heart-Disease-Classification-ML/
├── Heart_Disease_Classification.ipynb
├── heart_statlog_cleveland_hungary_final.csv
├── README.md
├── requirements.txt
└── images/
```

## Run in Google Colab
1. Upload `Heart_Disease_Classification.ipynb` to Google Colab.
2. Upload the CSV file and make sure its path matches the path used in the notebook.
3. Run the notebook cells in order.

## Run Locally
1. Install Python 3.10 or later.
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebook in Jupyter Notebook or JupyterLab.
4. Ensure the CSV path in the notebook points to the included dataset.
5. Run the cells in order.

## Disclaimer
For educational purposes only. Do not use this project to diagnose patients or make medical decisions.
