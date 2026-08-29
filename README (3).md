README

Project: Diabetes Risk Prediction

Overview
This notebook loads a diabetes risk dataset, performs basic exploration, selects a set of numeric features, and trains a Logistic Regression model to predict diabetes risk (Low, Moderate, High). Model performance is measured using accuracy and F1 score.

Dataset
File used: diabetes_risk.csv
Target column: diabetes_risk (categorical: Low, Moderate, High)

Requirements
The following Python libraries are used:
- numpy
- pandas
- seaborn
- scikit-learn

Install with:
pip install numpy pandas seaborn scikit-learn

Notebook Steps

1. Import Libraries
Imports numpy, pandas, and seaborn for data handling and visualization.

2. Load Data
Reads the dataset from diabetes_risk.csv into a pandas DataFrame.

3. Initial Inspection
Displays the first few rows using df.head() to check the data structure.

4. Drop Unused Columns
Removes the patient_id column since it is only an identifier and not useful for prediction.
Note: in the current notebook, this line does not save the result back to df, so the drop does not take effect unless corrected, for example:
df = df.drop(columns=['patient_id'])

5. Diet Type Column
There is a line intended to drop the diet_type column, but it contains a syntax error and will not run as written:
diet_type  df.drop(columns=['diet_type',''])
Corrected version:
df = df.drop(columns=['diet_type'])

6. Target Distribution
Checks the class distribution of diabetes_risk using value_counts() to see how many records fall into Low, Moderate, and High categories.

7. Summary Statistics
Uses df.describe() to view basic statistics (mean, std, min, max, etc.) for numeric columns.

8. Missing Values Check
Uses df.isnull().sum() to check for missing values in each column.

9. Import Modeling Libraries
Imports Pipeline, StandardScaler, LogisticRegression, train_test_split, cross_val_score, and f1_score from scikit-learn.
Note: f1_score is imported twice in the current notebook; the duplicate import can be removed.

10. Feature and Target Selection
Selects the following columns as input features (x):
- fasting_blood_sugar
- hba1c_level
- age
- bmi
- waist_circumference_cm
- blood_pressure_systolic
- blood_pressure_diastolic
- hours_sleep_per_night
- stress_level

The target (y) is set to diabetes_risk.

11. Reassigning df
The line df = x overwrites the original DataFrame with only the selected features. This means the original full dataset (including dropped or unused columns) is no longer accessible in later cells under the name df. This step is optional and can be removed if the full dataset is needed later.

12. Train-Test Split
Splits the data into training and test sets using an 80/20 split (test_size = 0.2) with a fixed random_state = 42 for reproducibility.

13. Build and Train Pipeline
Creates a pipeline with two steps:
- StandardScaler: scales numeric features to have mean 0 and standard deviation 1.
- LogisticRegression: the classification model.

The pipeline is fit on the training data, and accuracy is computed on the test data using pipeline.score(x_test, y_test).

14. View Accuracy
Displays the accuracy value computed in the previous step.

15. F1 Score
Generates predictions on the test set using pipeline.predict(x_test), then computes the F1 score using average='macro', which treats all three classes (Low, Moderate, High) equally regardless of class size.

Known Issues in Current Notebook

1. Cell 4 (df.drop(columns=['patient_id'])) does not reassign the result, so patient_id is not actually removed from df.

2. Cell 5 contains a syntax error and will raise an error if run:
diet_type  df.drop(columns=['diet_type',''])
This should be rewritten as:
df = df.drop(columns=['diet_type'])

3. Cell 9 imports f1_score twice. One of the two import lines can be deleted.

4. Cell 11 (df = x) overwrites df with only the selected feature columns. Any code after this point that expects the full original dataset will not have access to columns like diabetes_risk, city, gender, and so on, unless those are accessed from x or y directly.

5. Categorical columns (gender, city, diet_type, smoking_status, alcohol_consumption, income_bracket, family_history_diabetes, physical_activity_level) are not included in the current feature set (x). Only numeric columns are used for this model.

6. Missing values exist in smoking_status, alcohol_consumption, and income_bracket in the raw dataset, but since these columns are excluded from the current feature set, they do not affect the current model.

How to Run

1. Ensure diabetes_risk.csv is in the same directory as the notebook, or update the file path in the read_csv call.
2. Install the required libraries listed above.
3. Run the notebook cells in order from top to bottom.
4. Review the printed accuracy and F1 score at the end.

Output
The notebook prints:
- Model accuracy on the test set.
- Macro F1 score on the test set.
