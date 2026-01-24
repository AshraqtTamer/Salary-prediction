# Simple Linear Regression: Salary Prediction Based on Experience

This project demonstrates a **Simple Linear Regression** model used to predict employee salaries based on their years of experience. Although the initial heading mentioned US Housing Prices, the dataset provided focuses on the relationship between work experience and compensation.

## 📌 Project Overview

The objective is to establish a linear relationship between a single independent variable (Years of Experience) and a dependent variable (Salary). This model helps in understanding how much of an increase in salary can be expected for every additional year of experience.

## 📊 Dataset Description

The dataset `Salary_Data.csv` contains 30 observations:

* **YearsExperience**: The independent variable ().
* **Salary**: The target variable to be predicted ().

### Statistical Summary

* **Average Experience**: ~5.3 years.
* **Average Salary**: ~$76,003.
* **Correlation**: The pairplots indicate a very strong positive linear correlation between experience and salary.

## 🛠️ Tech Stack

* **Python**: Primary programming language.
* **Pandas/NumPy**: For data cleaning and matrix operations.
* **Matplotlib/Seaborn**: For plotting training/test results and error distributions.
* **Scikit-Learn**: Used for the `LinearRegression` model and performance metrics.

## 🚀 Model Workflow

### 1. Data Splitting

The data was split into **80% Training** (24 samples) and **20% Testing** (6 samples) to ensure the model can generalize to new data.

### 2. Training

A `LinearRegression()` model was fitted to the training data. The model calculates the line of best fit using the formula:



Where:

* **Slope ():** 9764.61 (Expected salary increase per year of experience).
* **Intercept ():** 24018.56 (Baseline salary for zero experience).

### 3. Evaluation

The model performs exceptionally well on this dataset:

* **R-Squared ():** 0.971 (Meaning 97.1% of the variance in salary is explained by experience).
* **Mean Squared Error (MSE):** 25,271,047.41.

## 📈 Visualizations

The project includes several key plots to validate the model:

* **Regression Line Plots**: Visualizing how well the blue line fits the red data points in both training and test sets.
* **Actual vs. Predicted**: A comparison line chart showing how closely the predictions follow the real values.
* **Error Value Plot**: A residual plot showing the difference (error) between the actual salary and the predicted salary for each test index.

## 💻 Usage Example

Based on the calculated coefficients, you can predict a salary manually:
For **1.1 years** of experience:
