# CO₂ Emission Prediction for Cars and Trucks | ML Regression Model 🌍📈

## Project Overview
This project focuses on predicting **Vehicle CO₂ Emissions** using machine learning techniques. The dataset contains various vehicle specifications such as Engine displacement, Horsepower, Weight, Transmission type, and Fuel efficiency (MPG). The goal is to analyze the relationship between these features and CO2 emissions and build predictive models.

## Objectives
* Perform **Exploratory Data Analysis (EDA)** to understand the dataset.
* Identify important factors affecting CO₂ emissions.
* Apply **machine learning models** to predict CO₂ emissions.
* Compare model performance to select the best model.

## Dataset Information
The dataset contains **2337 records** and **11 features** including:

* Car_Truck – Vehicle type
* EngDisp – Engine displacement
* RatedHP – Rated horsepower
* Transmission – Transmission type
* Weight – Vehicle weight
* Comp – Compression ratio
* AxleRatio – Axle ratio
* EVSpeedRatio – Electric vehicle speed ratio
* City_Highway – Driving condition
* MPG – Miles Per Gallon (Fuel efficiency)
* CO2 – Target variable (CO₂ Emission)

## Technologies Used 🛠️
* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Project Workflow
1. **Importing Libraries**
   * Imported Libraries of Python

2. **Data Collection**
    * Loaded Dataset
    * Information of the Dataset

3. **Data Cleaning**
    * Drops missing values.

4. **Exploratory Data Analysis**
   * Target Variable Distribution
   * Visualizing Featur Spread
   * Categorical Frequency
   * Feature relationships with CO₂ emissions
   * Multivariate Analysis with Correlation Matrix

5. **Data Preprocessing**
   * Encoded categorical variables.
   * Feature and target separation.
   * Train-test split.
   * Feature scaling using StandardScaler.


6. **Model Building**
   The following models were implemented:
   * Linear Regression
   * Decision Tree Regressor
   * Random Forest Regressor
   - Having Model Evaluation of => R² Score, Mean Absolute Error and Root Mean Square Error

7. **Comparison of Model**
    * Residual Analysis
    * R² Score Comparision

8. **Prediction on Unseen Data**
    * New data entered and predicted  Emmission.

## Model Performance 📊

| Model | R² Score | MAE | RMSE |
|-------|----------|-----|------|
| Linear Regression | 0.8243 | 31.29 | 47.86 |
| Decision Tree Regressor | 0.9785 | 5.44 | 16.75 |
| Random Forest Regressor | 0.9892 | 5.22 | 11.84 |

## Best Model 🏆
The **Random Forest Regressor** performed the best because:

* Highest R² score (**0.9892**)
* Lowest prediction errors
* Captures non-linear relationships effectively
* Provides stable and accurate predictions

## Key Insights 🔍
* Vehicle engine size, horsepower, and weight are strong predictors of emissions.
* Heavier and more powerful vehicles tend to produce more emissions.
* MPG has a strong negative correlation with CO2.
* Proper feature engineering and preprocessing significantly improve model performance.
* Ensemble models like Random Forest perform better on structured tabular data.

## Conclusion
This project demonstrates that machine learning models can effectively predict Vehicle CO₂ emissions. Among all models, **Random Forest provided the best performance** due to its ability to capture complex relationships in the data.

## How to Run the Project ▶️
1. Clone the repository 
2. Install dependencies
3. Run Jupyter Notebook

## Author
Jinesh Khalas