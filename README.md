# CO₂ Emissions Per Capita Prediction Using Machine Learning

A machine learning project completed as part of the **AI/ML Virtual Internship — Shell & Edunet Foundation (AICTE)**. The project explores country-level climate and socioeconomic data to analyze CO₂ emission trends and build a regression model for estimating CO₂ emissions per capita.

## Project Overview

This project applies data analysis and machine learning techniques to study the relationship between socioeconomic indicators and CO₂ emissions per capita.

The workflow covers:
- Data collection, cleaning, and preprocessing.
- Exploratory Data Analysis (EDA).
- Feature selection and model development.
- Hyperparameter tuning and model evaluation.
- Historical trend analysis and CAGR-based projections for selected countries.

## Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model | Random Forest Regressor |
| Model Selection | RFECV, RandomizedSearchCV |
| Environment | Jupyter Notebook |

## Dataset

The project uses country-level climate and socioeconomic data sourced from the provided climate dataset.

- **Records:** 1,700
- **Variables:** 18
- **Target variable:** CO₂ emissions per capita
- **Predictors:** Selected socioeconomic, energy, and environmental indicators.

The dataset was inspected and prepared before being used for analysis and model training.

## Project Workflow

### 1. Data Cleaning and Preprocessing

- Imported the raw Excel dataset using Pandas.
- Inspected dataset structure, column names, data types, and missing values.
- Handled the dataset's initial header formatting.
- Removed empty rows and duplicate records.
- Renamed and selected relevant columns.
- Exported the cleaned dataset for subsequent analysis.

### 2. Exploratory Data Analysis

Performed exploratory analysis to understand patterns in the dataset.

- Analyzed CO₂ emissions per capita across years.
- Examined average emission trends over time.
- Visualized relationships between emissions, population, and other socioeconomic indicators.
- Used line plots and descriptive statistics to understand the data.

### 3. Feature Selection

Applied **Recursive Feature Elimination with Cross-Validation (RFECV)** to identify relevant predictors.

- Started with 8 candidate features.
- Selected 7 features through RFECV.
- Used cross-validation to guide feature selection.

### 4. Model Development and Hyperparameter Tuning

Developed a regression pipeline using the **Random Forest Regressor** from Scikit-learn.

Applied `RandomizedSearchCV` to explore hyperparameter combinations and tune model performance.

The recorded model configuration was:

| Parameter | Value |
|---|---:|
| n_estimators | 800 |
| max_depth | 30 |
| min_samples_split | 5 |
| min_samples_leaf | 2 |

### 5. Model Evaluation

Evaluated the model using an 80:20 train-test split.

| Metric | Result |
|---|---:|
| Training records | 1,348 |
| Testing records | 338 |
| R² Score | 0.9858 |
| RMSE | 0.5219 tonnes per capita |

**Interpretation:** The model achieved an R² score of 0.9858 on the held-out test partition, with an RMSE of 0.5219 tonnes per capita.

These results describe performance on this particular split and should not be interpreted as proof of generalization to unseen countries or future years.

### 6. Historical Trend-Based Projections

Used historical Compound Annual Growth Rate (CAGR) calculations to estimate potential future CO₂ emission trends for five countries:

- India
- United States
- Pakistan
- Russia
- New Zealand

These projections are based on historical growth patterns and assume those patterns continue. They are exploratory estimates, not validated forecasts.

## Key Outcomes

- Processed a dataset containing 1,700 records and 18 variables.
- Conducted exploratory analysis of country-level CO₂ emission trends.
- Reduced the candidate feature set from 8 to 7 using RFECV.
- Built and tuned a Random Forest regression model.
- Recorded a test R² score of 0.9858 and RMSE of 0.5219 tonnes per capita.
- Generated historical CAGR-based projections for five countries.

## Limitations and Future Improvements

The project has several opportunities for improvement:

1. **Generalization testing:** Use country-based validation, such as GroupKFold, to evaluate performance on countries not represented in training data.
2. **Temporal validation:** Use chronological train-test splits to evaluate predictions on later years.
3. **Feature selection:** Reassess feature selection and preprocessing decisions to ensure they are statistically and domain justified.
4. **Forecasting:** Compare CAGR-based projections with time-series forecasting approaches.
5. **Model comparison:** Evaluate alternative regression models, such as Linear Regression, Gradient Boosting, and XGBoost.

## Repository Contents

The repository contains the Jupyter notebooks used for data preprocessing, exploratory analysis, model development, and evaluation, along with the supporting project files.

## Internship

**AI/ML Virtual Internship — Shell & Edunet Foundation (AICTE)**

This project was completed as part of the virtual AI/ML internship programme.
