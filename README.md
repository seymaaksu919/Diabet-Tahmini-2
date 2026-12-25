## Project Overview

This project focuses on predicting diabetes using machine learning classification algorithms. The Pima Indians Diabetes Dataset is used to analyze patient data and predict whether a person has diabetes.

Different classification algorithms are implemented and evaluated to compare their performance.

## Dataset

- **Dataset:** Pima Indians Diabetes Dataset
- **Number of Samples:** 768
- **Number of Features:** 8
- **Target Variable:** Outcome
  - `0`: No Diabetes
  - `1`: Diabetes

### Features
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. **Data Exploration**
   - Dataset information and statistical analysis
   - Missing value analysis
   - Zero value detection
   - Data visualization

2. **Data Preprocessing**
   - Replacing zero values with median values
   - Train-test split
   - Feature scaling with StandardScaler

3. **Model Building**
   - AdaBoost Classifier
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
   - Support Vector Machine (SVM)

4. **Hyperparameter Optimization**
   - GridSearchCV
   - 5-fold Cross-Validation
   - Model parameter tuning

5. **Model Evaluation**
   - Accuracy Score
   - Precision
   - Recall
   - F1-Score
   - Confusion Matrix

## Model Performance

The following accuracy scores were obtained in the notebook:

| Algorithm | Accuracy |
|---|---:|
| AdaBoost (Tuned) | 75.97% |
| Logistic Regression (Tuned) | 75.32% |
| KNN (Tuned) | 76.19% |
| SVM | 77.92% |

**Best Accuracy:** SVM – 77.92%

*Note: Different train-test split ratios were used in the notebook, so these results are not a direct comparison under identical conditions.*

## Feature Importance

Feature importance was also analyzed using the AdaBoost Classifier to understand which features contribute most to the model's predictions.
