# Diabetes Prediction App

## Overview
Diabetes Prediction App is a desktop machine learning application that predicts diabetes risk based on medical input features. It uses a trained **Random Forest Classifier** and provides a PyQt5 graphical interface for entering patient values, displaying prediction results, showing probability, and storing prediction history in SQLite.

## AI Focus
This project is an applied machine learning project. The AI part is a supervised classification model trained to predict the target variable `Outcome` from health-related features.

The uploaded code includes:

- Training script using Scikit-learn.
- Random Forest classification model.
- Train/test split.
- Accuracy evaluation.
- Model saving with pickle.
- Desktop inference UI.
- SQLite database for prediction records.
- Packaged executable in `dist/`.

## Problem
Diabetes screening can benefit from quick risk estimation based on measurable clinical indicators. The app provides a simple machine learning tool that predicts whether a patient may be diabetic based on input values.

This is not a replacement for a doctor. It is a demo ML decision-support application.

## Features Used by the Model
The model uses the following input features:

```text
Glucose
BMI
Age
BloodPressure
Insulin
```

Target:

```text
Outcome
```

## Model
The training script uses:

```text
RandomForestClassifier(n_estimators=100, random_state=42, class_weight='balanced')
```

The model is saved as:

```text
models/diabetes_rf.pkl
```

## Data Handling
The training code loads data from the SQLite table `predictions`. It cleans invalid zero values for selected medical fields:

```text
Glucose
BloodPressure
BMI
```

Rows with missing values after cleaning are dropped before training.

## AI Results / Model Performance
The project includes the model training code and dataset file, but no saved final classification report was found in the submitted files. Therefore, only the available values are documented.

### Available Dataset Details
| Item | Value |
|---|---:|
| CSV dataset | `diabetes_data.csv` |
| Dataset size | **768 records × 6 columns** |
| Input features | `Glucose`, `BMI`, `Age`, `BloodPressure`, `Insulin` |
| Target | `Outcome` |
| Image/video data | Not applicable |

### Training Setup
| Item | Value |
|---|---|
| Model | `RandomForestClassifier` |
| Number of trees | **100** |
| Class balancing | `class_weight='balanced'` |
| Random seed | **42** |
| Train/test split | **80% train / 20% test** |
| Split code | `train_test_split(test_size=0.2, random_state=42)` |
| Epochs | Not applicable for Random Forest |
| Accuracy threshold in code | **0.80** |

### Metrics Found
| Metric | Value |
|---|---|
| Accuracy | Not saved in submitted files |
| Precision | Not calculated/saved |
| Recall | Not calculated/saved |
| F1-score | Not calculated/saved |
| Benchmark / baseline | Not found |

Important: the training script currently reads training rows from the SQLite `predictions` table, not directly from `diabetes_data.csv`. The included databases are empty or almost empty, so claiming a final Accuracy would be fake unless the model is retrained and the output is saved.

## Application Workflow
1. User opens the desktop app.
2. User enters medical values.
3. App loads the trained Random Forest model.
4. Input values are converted to a DataFrame.
5. Model predicts outcome and probability.
6. Result is displayed in the UI.
7. Prediction is saved to SQLite with timestamp.
8. Prediction history is shown in a table.

## Technology Stack
- Python
- Scikit-learn
- Pandas
- PyQt5
- SQLite
- Pickle
- PyInstaller executable packaging

## Project Structure
```text
DiabetesPredictionApp/
├── app.py
├── train_model.py
├── setup_db.py
├── diabetes.db
├── diabetes_data.csv
├── models/
│   └── diabetes_rf.pkl
├── dist/
│   └── DiabetesPredictor.exe
└── icon.ico
```

## Training the Model
```bash
python train_model.py
```

## Running the App
```bash
python app.py
```

## Strengths
- Simple and understandable ML workflow.
- Desktop interface makes the project easy to demonstrate.
- Prediction history is stored in a database.
- Random Forest is suitable for tabular medical data.
- The project includes an executable build.

## Limitations
- Medical prediction is sensitive and should not be treated as diagnosis.
- The dataset and evaluation details should be documented more clearly.
- More metrics should be added: precision, recall, F1-score, ROC-AUC.
- The model should be validated on a clean external dataset.
- Input validation should be stricter for real clinical use.

## Future Improvements
- Add confusion matrix and classification report.
- Add ROC curve and feature importance visualization.
- Add SHAP explanations.
- Add model comparison with Logistic Regression, XGBoost, and SVM.
- Add exportable patient prediction report.
- Add stronger database schema for training records vs prediction records.

## Summary
Diabetes Prediction App is a compact applied ML project that demonstrates tabular classification, desktop inference, model persistence, and database-backed prediction history.
