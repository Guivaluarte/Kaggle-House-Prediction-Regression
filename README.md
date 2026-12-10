# House Prices: Advanced Regression Techniques

**Predicting residential property prices through exploratory data analysis, data preprocessing, and machine learning.**

## Overview

This project explores the application of machine learning techniques to predict residential property prices using the [Kaggle House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques) competition dataset.

Developed as an initial hands-on machine learning project, its primary objective was to establish fundamental data science and predictive modeling skills while gaining practical experience with the end-to-end regression workflow.

The project focuses on understanding the underlying dataset, identifying relevant patterns and relationships, preparing heterogeneous data for modeling, and evaluating predictive performance through cross-validation.

## Project Workflow

The solution follows a structured machine learning pipeline, divided into four main stages.

### 1. Exploratory Data Analysis (EDA)

The first stage focused on understanding the dataset's structure, distributions, and relationships between variables.

Key activities included:

- Visualizing numerical and categorical features to understand their distributions.
- Investigating correlations between variables and the target property price.
- Identifying patterns, potential relationships, and relevant features.
- Examining missing data to understand its distribution and potential meaning.

This stage provided the foundation for subsequent preprocessing and modeling decisions.

### 2. Data Preprocessing and Feature Encoding

Data preprocessing focused on preparing the dataset for machine learning while preserving meaningful information.

**Missing Value Treatment**

Missing values were investigated individually rather than being treated uniformly.

In particular, some missing entries represented the actual absence of a property feature rather than unavailable information. These cases were assigned the value `None` to preserve their semantic meaning.

**Categorical Feature Encoding**

Categorical variables were transformed into numerical representations using different encoding strategies:

- **Ordinal Encoding:** Applied to categorical variables with an inherent order.
- **One-Hot Encoding:** Used to represent nominal categorical variables without introducing artificial ordinal relationships.
- **Binary Encoding:** Binary features were mapped to numerical values (`0` and `1`).

### 3. Model Development

A **Linear Regression** model from Scikit-learn was selected as the initial predictive approach.

The model was implemented through a Scikit-learn Pipeline, organizing the modeling workflow into a structured and reproducible process.

This provided a baseline for understanding the relationship between input features and residential property prices.

### 4. Model Evaluation and Validation

Model performance was assessed using **Cross-Validation** to evaluate how consistently the model performed across different data splits.

This approach provided a more robust assessment of generalization than relying exclusively on a single training and validation split.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Scikit-learn | Preprocessing, regression pipeline, and cross-validation |
| Jupyter Notebook | Interactive development and experimentation |
| Kaggle | Dataset and competition environment |

## Key Learning Outcomes

This project provided practical experience with:

- Structuring an end-to-end machine learning workflow.
- Performing exploratory data analysis and interpreting feature relationships.
- Understanding missing data and distinguishing between absent and unavailable information.
- Applying categorical encoding techniques.
- Implementing regression models using Scikit-learn.
- Building reproducible machine learning pipelines.
- Applying cross-validation to assess model performance.

## Future Improvements

Potential next steps to improve predictive performance and expand the project include:

- Implementing more advanced regression algorithms, such as Ridge, Lasso, Random Forest, and Gradient Boosting.
- Exploring feature engineering and feature selection techniques.
- Investigating outliers and applying appropriate transformations to highly skewed variables.
- Comparing models using consistent cross-validation strategies.
- Performing hyperparameter optimization.
- Evaluating additional regression metrics, including RMSE, MAE, and R².
- Comparing local validation performance against the Kaggle competition leaderboard.

## Project Context

This repository represents an initial iteration in a broader journey into data science and machine learning, emphasizing practical implementation, experimentation, and continuous improvement.

The objective is not only to develop predictive models, but also to understand the reasoning behind data preparation, model selection, and performance evaluation.
