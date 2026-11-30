# Team-Analytix_EDS_Project

# Diabetes Prediction Using Statistical Learning Techniques


## 1. Project Demonstration Video

**Demonstration Video:** :- https://drive.google.com/file/d/1qkgRg6hlqnDmtoP-ZXN2Uu2kwDz-UjTM/view?usp=sharing

The video demonstrates the problem statement, dataset, preprocessing pipeline, classification models, evaluation results, and key findings. File is too large so not able to upload in the repository.

## 2. Project Overview

This project uses the 2021 Behavioral Risk Factor Surveillance System (BRFSS) dataset from the Centers for Disease Control and Prevention (CDC) to classify individuals into three categories:

- Diabetes
- No Diabetes
- Prediabetes

The project applies three machine learning algorithms:

1.Majority-Class Baseline
2. Multinomial Logistic Regression
3. Decision Tree
4. Random Forest
5. Tuned Random Forest

A majority-class baseline is  used to compare the performance of the trained models. The models are evaluated using Accuracy, Macro Precision, Macro Recall, and Macro F1-score.

**Objective:** To investigate how statistical learning techniques can classify diabetes status using health, lifestyle, and demographic survey information.

This project is intended for educational and analytical purposes and is not a medical diagnostic tool.

## 3. Repository Contents

- `Data Preprocessing.ipynb` – Data loading, cleaning, feature selection, preprocessing, and class balancing.
- `SMOTE.ipynb` – Class imbalance handling using SMOTENC and RandomUnderSampler.
- `Regression_Decision_Trees_Random_Forests.ipynb` – Model development, hyperparameter tuning, predictions, and evaluation.
- `EDS_Project Report/` – Project report.
Model evaluation graphs, confusion matrices, and feature-importance visualizations are in the report.
- 

## 4. Dataset

The project uses the **2021 Behavioral Risk Factor Surveillance System (BRFSS)** dataset collected by the CDC.

- Original dataset size: approximately 438,693 responses and 303 columns.
- Selected variables: health, lifestyle, and demographic features relevant to the project.
- Target variable: `DiabetesStatus`.
- Target classes:
  - 1 – Diabetes
  - 3 – No Diabetes
  - 4 – Prediabetes

The original dataset was downloaded in XPT format and converted into CSV format using Python. Data cleaning, feature selection, and class balancing were performed before model development.


**Official dataset source:**

https://www.cdc.gov/brfss/annual_data/annual_2021.html

The raw dataset is not included in this repository because of its large file size. Please download the 2021 dataset from the official CDC source and follow the preprocessing notebook.

## 5. Data Preprocessing

The following steps were performed:

1. Converted the original XPT dataset into CSV format.
2. Selected relevant health, lifestyle, and demographic variables.
3. Removed rows containing null or invalid missing values.
4. Transformed selected variables and renamed columns.
5. Divided the data into training and testing sets using an 80:20 split.
6. Applied SMOTENC to address minority-class imbalance in the training data.
7. Applied RandomUnderSampler to reduce the majority class.

## 6. Models Implemented

- **Majority-Class Baseline:** Predicts the most frequent class and provides a reference for comparison.
- **Multinomial Logistic Regression:** Performs classification across the three diabetes categories.
- **Decision Tree:** Uses decision rules based on input features.
- **Random Forest:** Combines multiple decision trees to improve classification performance.
- **Tuned Random Forest:** Uses GridSearchCV with five-fold cross-validation to explore model hyperparameters.

## 7. Results and Performance Comparison

The models were evaluated on the same test dataset containing 27,935 observations.

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---:|---:|---:|---:|
| Majority Baseline | 0.2451 | 0.0817 | 0.3333 | 0.1312 |
| Logistic Regression | 0.5982 | 0.4477 | 0.4635 | 0.4331 |
| Decision Tree | 0.7229 | 0.4576 | 0.4507 | 0.4515 |
| Random Forest | 0.7020 | 0.4591 | 0.4675 | 0.4626 |
| Tuned Random Forest | 0.7205 | 0.4727 | 0.4753 | 0.4739 |

### Key Findings

- The Decision Tree achieved the highest accuracy of 0.7229.
- The tuned Random Forest achieved the highest macro F1-score of 0.4739.
- The tuned Random Forest provided the best balance across the three classes.
- All trained models performed better than the majority-class baseline.
- Feature importance analysis was used to examine the contribution of health and lifestyle variables.

Confusion matrices and feature-importance graphs are included in the project results and final report.

## 8. Libraries and Dependencies

The project uses Python and the following libraries:

- Pandas
- NumPy
- Scikit-learn
- Imbalanced-learn
- Matplotlib
- Seaborn
- Xport

## 9. How to Run the Project

The notebooks contain the complete implementation and previously executed outputs.

1. Clone or download this GitHub repository.
2. Download the 2021 BRFSS dataset from the official CDC source.
3. Place the dataset in the location expected by the preprocessing notebook, or update the file path in the notebook.
4. Open the notebooks using Google Colab or Jupyter Notebook.
5. Install any missing dependencies.
6. Run the preprocessing notebook first.
7. Run the model development and evaluation notebook using the processed data.

To install the main dependencies, run:

```bash
pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn xport
```

The notebooks can also be opened directly in Google Colab.

## 10. Limitations

- The BRFSS dataset is based on self-reported survey responses.
- Some responses may contain reporting errors or missing information.
- The target classes are imbalanced, particularly the Prediabetes category.
- The dataset does not contain all possible clinical and genetic factors associated with diabetes.
- The models are intended for educational analysis and not medical diagnosis.

## 11. Team Members

- Upputuri Nikhil Sai - SE24UCSE046
- Kanuparthi Shylika Reddy - SE24UCSE077
- Susrutha Kurra - SE24UCSE029

## 12. Final Project Report

The complete project report, including methodology, experiments, results, analysis, and references, is available in the repository under the EDS_Project Report folder.
