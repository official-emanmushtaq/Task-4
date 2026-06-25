# Predicting Insurance Claim Amounts

This project builds a linear regression model to predict medical insurance costs based on personal attributes from the "Medical Cost Personal Dataset".

## Project Overview

* **Task:** Predicting Insurance Claim Amounts
* **Dataset:** Medical Cost Personal Dataset
* **Developer:** Eman Mushtaq
* **Submitted To:** DevelopersHub Corporation

## Methodology

The project follows a standard machine learning workflow:

1.  **Data Loading & Preprocessing:** The dataset was loaded and verified. No missing values were found.
2.  **Exploratory Data Analysis (EDA):** Visualized the distribution of insurance charges, BMI, and age. Analyzed correlations between features (notably the strong correlation between smoker status and charges).
3.  **Feature Encoding:** Categorical variables (`sex`, `smoker`, `region`) were converted into numerical format using `LabelEncoder`.
4.  **Modeling:** A **Linear Regression** model was trained to predict the `charges` variable.
5.  **Evaluation:** The model was evaluated using:
    *   **Mean Absolute Error (MAE):** ~4186.51
    *   **Root Mean Squared Error (RMSE):** ~5799.59
    *   **R² Score:** ~0.783

## Results

* **Model Performance:** The model explains approximately 78.3% of the variance in insurance charges.
* **Key Insights:** Smoking status is the most significant factor affecting insurance costs, followed by age and BMI.
