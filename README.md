# Insurance
Machine learning project for understanding how the EDA, Data cleaning and per-processing, Feature Engineering and Extration works
# Project Overview
This project focuses on analysing medical insurance data using Python and Machine Learning data preprocessing techniques. The main objective is to understand the factors associated with medical insurance charges by performing Exploratory Data Analysis (EDA), Data Cleaning, Feature Engineering, Feature Scaling and Feature Selection.

The project explores different numerical and categorical features, identifies patterns and relationships within the dataset, and prepares a refined dataset for further Machine Learning applications.
# Project Objective
Understand and analyse the medical insurance dataset.

Perform Exploratory Data Analysis (EDA) to identify patterns and distributions.

Detect missing values, duplicate records and potential outliers.

Clean and preprocess the dataset.

Convert categorical variables into numerical representations.

Create new features using Feature Engineering.

Apply Feature Scaling to numerical features.

Identify relevant features using statistical techniques.

Prepare a final dataset for further Machine Learning model development.
#  Dataset Description
The project uses a medical insurance dataset (insurance.csv) containing information about individuals and their insurance charges.

Dataset Features:

Feature: Description

age: Age of the individual

sex: Gender of the individual

bmi: Body Mass Index

children: Number of children

# Technologies & Libraries Used

Python – Programming language.

Jupyter Notebook – Development environment.

Pandas – Data manipulation and analysis.

NumPy – Numerical operations.

Matplotlib – Data visualization.

Seaborn – Statistical data visualization.

Scikit-learn – Feature scaling.

SciPy – Statistical analysis and hypothesis testing.

smoker: Smoking status

region: Residential region

charges: Medical insurance charges (Target Variable)
# Project Workflow

1. Data Loading
   Imported the required Python libraries.
   Loaded the insurance dataset using Pandas.
   Examined the initial dataset structure.
2. Exploratory Data Analysis (EDA)
   Checked dataset shape, columns and data types.
   Generated descriptive statistical summaries.
   Checked missing values.
   Visualized numerical features using histograms.
   Analysed categorical features using count plots.
   Identified potential outliers using box plots.
   Examined relationships between numerical features using a correlation heatmap.
3. Data Cleaning and Preprocessing
   Created a copy of the original dataset.
   Removed duplicate records.
   Checked missing values and data types.
   Converted categorical values into numerical representations.
   Applied One-Hot Encoding to the region column.
   Renamed categorical columns for better understanding.
4. Feature Engineering
   Created a new bmi_category feature using BMI values.
   Divided BMI values into four categories:
     Underweight
     Normal
     Overweight
     Obese
   Applied One-Hot Encoding to the newly created BMI category.
5. Feature Scaling
   Applied StandardScaler to numerical features.
   Scaled the age, BMI and children columns.
   Brought numerical features to a comparable scale.
6. Feature Extraction and Selection
   Applied statistical techniques to understand the relationship between input features and medical insurance charges.

Pearson Correlation:
Measured the linear relationship between numerical features and insurance charges.
Compared correlation values to understand feature relationships.

Chi-Square Test:
Analysed the association between categorical features and grouped insurance charges.
Used a significance level of 0.05.
Examined p-values to identify statistically significant associations.

7. Final Dataset Preparation
   Selected relevant features based on the analysis.
   Created a final processed dataset containing selected input features and the target variable charges.


