# Forest Fires Prevention: Data Science Summative Project

## 1. Project Overview

Wildfires pose a significant threat to forests, biodiversity, ecosystems, and nearby communities. Understanding the environmental and weather conditions associated with forest fires can help forestry management organisations improve fire monitoring and prevention strategies.

This project applies data science and machine learning techniques to historical forest fire data to investigate patterns associated with fire occurrences and burned areas.

The project was undertaken as part of the Moringa School Data Science programme.

## 2. Business Problem

A forestry management company wants to use historical fire data to identify patterns that may contribute to wildfire occurrence and severity.

The company requires data-driven insights that can support:
- Identification of environmental conditions associated with forest fires.
- Estimation of the area potentially affected by fires.
- Classification of fires into high-risk and low-risk categories.
- Development of more informed wildfire prevention and monitoring strategies.

## 3. Project Objectives

The main objectives are to:

1. Explore and understand the Forest Fires dataset.
2. Identify relationships between environmental variables and burned area.
3. Develop regression models to predict the area affected by forest fires.
4. Apply regularisation techniques using Ridge and Lasso regression.
5. Develop a Logistic Regression classifier to distinguish high-risk and low-risk fires.
6. Evaluate and compare model performance.
7. Provide recommendations based on the analysis.

## 4. Dataset Description

The project uses the Forest Fires dataset from the UCI Machine Learning Repository.

**Dataset:** Forest Fires  
**Source:** UCI Machine Learning Repository  
**Dataset ID:** 162  
**Observations:** 517  
**Features:** 12 predictors and 1 target variable.

The dataset contains geographical, temporal, and meteorological information.

Key variables include:

- X and Y: Spatial coordinates.
- Month and Day: Time of fire occurrence.
- FFMC: Fine Fuel Moisture Code.
- DMC: Duff Moisture Code.
- DC: Drought Code.
- ISI: Initial Spread Index.
- Temperature: Recorded temperature.
- RH: Relative humidity.
- Wind: Wind speed.
- Rain: Recorded rainfall.
- Area: Burned forest area in hectares.

## 5. Data Preparation and Exploratory Data Analysis

The analysis involved:
- Inspecting dataset structure and summary statistics.
- Checking for missing values and duplicate observations.
- Examining distributions of numerical variables.
- Identifying potential outliers using the IQR method.
- Investigating relationships between predictors and burned area.
- Exploring categorical patterns across months and days.
- Applying one-hot encoding to categorical predictors.
- Splitting data into training and testing sets.

The burned area variable was highly right-skewed, with many observations recording zero or relatively small burned areas.

## 6. Regression Modelling

Regression models were developed to predict the continuous burned area.

The models investigated included:

- Baseline Multiple Linear Regression.
- Log-transformed Linear Regression.
- Polynomial Regression.
- Ridge Regression.
- Lasso Regression.
- Hyperparameter-tuned Ridge and Lasso Regression.

### Regression Model Results

| Model | R² Score | MAE | MSE |
|---|---:|---:|---:|
| Baseline Linear Regression | 0.0148 | 24.5267 | 11613.6745 |
| Polynomial Regression | 0.0160 | 24.4113 | 11598.8223 |
| Ridge Regression | 0.0146 | 24.3605 | 11615.4792 |
| Lasso Regression | -0.0001 | 24.5812 | 11789.1027 |
| Tuned Ridge Regression | 0.0053 | 24.1858 | 11724.9462 |
| Tuned Lasso Regression | -0.0062 | 24.1814 | 11860.4604 |

Polynomial Regression achieved the highest R² score and lowest MSE among the tested regression models, although its improvement over the baseline was marginal.

The low R² scores indicate that the models explained very little of the variation in burned area.

## 7. Model Diagnostics and Regularisation

Regression diagnostics included:
- Residual analysis.
- Residual normality assessment.
- Cook's Distance for identifying influential observations.
- Variance Inflation Factor (VIF) for assessing multicollinearity.

The VIF results did not indicate severe multicollinearity among the predictors.

Ridge and Lasso regression were also evaluated to assess whether regularisation could improve predictive performance.

However, neither method produced a substantial improvement in the test results.

## 8. Classification Modelling

A Logistic Regression model was developed to classify forest fires into two risk categories.

The 75th percentile of burned area, approximately 6.57 hectares, was used as the classification threshold.

- Low-Risk: Burned area at or below the threshold.
- High-Risk: Burned area above the threshold.

The resulting dataset contained 388 low-risk observations and 129 high-risk observations.

The classification model used feature scaling and a stratified train-test split.

### Classification Results

| Metric | Score |
|---|---:|
| Accuracy | 59.62% |
| Precision | 27.78% |
| Recall | 38.46% |
| F1 Score | 32.26% |
| ROC-AUC | 55.72% |

The classifier demonstrated limited predictive ability, particularly in identifying high-risk fires.

## 9. Key Findings

The analysis produced several important findings:

1. Burned area was highly right-skewed, with many fires affecting relatively small areas and a few observations involving substantially larger areas.
2. Temperature, DMC, and other environmental variables showed relatively weak individual linear correlations with burned area.
3. Polynomial Regression performed marginally better than the other tested regression models.
4. Ridge and Lasso regularisation did not substantially improve predictive performance.
5. Logistic Regression achieved limited classification performance, with a high-risk recall of 38.46%.
6. The available predictors were insufficient for reliably predicting the severity of forest fires.

## 10. Recommendations

Based on the findings, the following recommendations are proposed:

- Improve the collection of environmental and geographical data.
- Incorporate additional predictors such as vegetation characteristics, fuel availability, and more detailed weather measurements.
- Investigate more advanced nonlinear machine learning models.
- Collect additional historical fire observations to improve model development.
- Use predictive models alongside field observations and expert assessments rather than relying on them as standalone decision-making systems.
- Strengthen monitoring during periods and under conditions associated with increased fire activity.

## 11. Limitations

The project encountered several limitations:

- The dataset contains a relatively small number of observations.
- Burned area is highly skewed and contains extreme values.
- The available predictors explain very little variation in burned area.
- Regression models demonstrated weak predictive performance.
- The classification model had limited ability to identify high-risk fires.
- The selected classification threshold is an analytical choice and does not represent an independently validated operational fire-risk standard.

## 12. Final Model Recommendation

Polynomial Regression is recommended as the strongest regression candidate among the models evaluated because it achieved the highest R² score and lowest MSE.

However, its explanatory power remains very low.

Logistic Regression provides an exploratory approach to categorising fires by risk level, but its classification performance is also limited.

Neither model is sufficiently reliable for independent operational wildfire prediction. Further data collection, feature engineering, and model improvement are necessary before practical deployment.

## 13. Tools and Technologies

The project used:

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- UCI Machine Learning Repository

## 14. Repository Contents

The repository contains the Jupyter Notebook documenting the data science workflow, analysis, visualisations, modelling, evaluation, findings, and recommendations.

## 15. Conclusion

This project investigated historical forest fire patterns using exploratory data analysis, regression, regularisation, and classification techniques.

Although the models achieved limited predictive performance, the analysis provided useful insights into the characteristics and limitations of the available dataset.

The findings highlight the importance of better data collection and more advanced modelling approaches in supporting effective wildfire prevention and management.

