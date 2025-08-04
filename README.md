## Problem Statement

Rental bikes are increasingly being introduced in many urban cities to enhance mobility and convenience. However, ensuring bikes are available and accessible at the right time is crucial to minimize wait times and maintain user satisfaction. The central challenge of this project is to predict the number of bikes required each hour, allowing operators to rebalance their fleets proactively and sustain a stable, responsive supply across the city.

## Methodology

1. **Data Collection & Loading**

   - Imported the `SeoulBikeData.csv` dataset.
   - Performed initial inspection with `head()`, `info()`, and `describe().T` to understand structure and summary statistics.

2. **Data Cleaning & Preprocessing**

   - Renamed columns for consistency and readability.
   - Converted the `date` column to datetime format.
   - Filtered out non-functioning days to focus on actual rental activity.
   - Extracted time-based features like day of week, month, year, weekend indicator, and workday flag.
   - Dropped redundant columns (e.g., original `date`, `functioning_day`).

3. **Exploratory Data Analysis (EDA)**

   - Generated a correlation heatmap to identify relationships between features.
   - Visualized monthly trends of average bike rentals vs. temperature.
     ![Bar + Line Plot](./images/monthly_rented_bikes_vs_temp.png)
   - Plotted average hourly rental counts differentiated by workday status.
   - Created scatter plots of each feature against the target to inspect linearity and outliers.

4. **Feature Engineering**

   - Applied label-encoding to all categorical variables (seasons, holidays, day names).
   - Examined distribution of the target variable (`rented_bike_count`) via histogram and Q–Q plot.
   - Tested transformations (log, square root, cube root) and selected a `square root transformation` to normalize the target.
     ![Testing transformations](./images/testing_transformations.png)

5. **Model Building & Evaluation**

   - Defined a reusable `predict()` function to train and evaluate models with a 20% test set split and RobustScaler.
     ![Predict function](./images/predict_function.png)
   - Trained and tested multiple regressors (machine learning algorithms):

     - Linear Regression
     - Decision Tree Regressor
     - Random Forest Regressor

   - Evaluated models using R², adjusted R², and Root Mean Squared Error (RMSE).
   - Compared model performance to identify the most accurate algorithm for hourly demand prediction.

## Results

| Model                   | R² Score | Adjusted R² | RMSE    |
| ----------------------- | -------- | ----------- | ------- |
| Linear Regression       | _0.49_   | _0.48_      | _8.843_ |
| Decision Tree Regressor | _0.61_   | _0.60_      | _7.737_ |
| Random Forest Regressor | _0.80_   | _0.79_      | _5.533_ |

> **Key Finding:** The Random Forest model delivered the highest R² and lowest RMSE, indicating it is the best fit for predicting hourly bike demand.

![Random forest](./images/random_forest_regressor.png)

## Conclusion

Predictive modeling of hourly bike rentals provides actionable insights for fleet management by forecasting demand peaks and troughs. In this study, preprocessing steps—time-based feature extraction and target transformation—enhanced model performance. Among tested algorithms, ensemble methods (particularly Random Forest) outperformed simpler linear and tree-based models, achieving superior accuracy and robustness.

## Recommendations

- **Deploy the Random Forest model** in a production environment with automated pipelines for data ingestion, preprocessing, and real-time inference.
- **Integrate external data sources** (e.g., public events, transit schedules) to capture additional variance in rental patterns.
- **Implement dynamic rebalancing** strategies to redistribute bikes ahead of predicted demand surges, reducing customer wait times and lost rentals.

## Future Work

- Try different forecasting approaches that focus on time patterns, such as daily or weekly trends.
- Include specific station or neighborhood data to improve local demand estimates.
- Create simple visual tools to show how factors like weather or time of day affect predictions.
- Set up a process to update the model regularly so it stays accurate as usage changes.
