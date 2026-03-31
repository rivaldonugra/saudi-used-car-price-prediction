# Used Car Price Prediction
The Used Car Price Prediction project is a machine learning project where a model predicts the selling price of a used car.  
The main goal of this project is to provide car price predictions based on criteria such as car brand, mileage, and year of manufacture — helping users determine a competitive price by building a machine learning model that estimates prices based on vehicle specifications.   This model is designed as a price recommendation system that can be integrated into a marketplace platform.

# Project Flow
## Dataset
The dataset used in this project can be accessed via the following link: https://www.kaggle.com/datasets/turkibintalib/saudi-arabia-used-cars-dataset  
The dataset comes from syarah.com, a used car sales website, and consists of used car listings available on the platform.  
The dataset before cleaning contains 8,248 rows with the following attributes:

| **Attribute** | **Data Type** | **Description**                                       |
| ------------- | ------------- | ----------------------------------------------------- |
| Link          | Object        | Car listing URL                                       |
| Make          | Object        | Car brand                                             |
| Type          | Object        | Car type or model                                     |
| Year          | Integer       | Year of manufacture                                   |
| Origin        | Object        | Country of origin                                     |
| Color         | Object        | Car color                                             |
| Options       | Object        | Feature level (Standard, Semi Full, Full)             |
| Engine_Size   | Float         | Engine displacement in liters                         |
| Fuel_Type     | Object        | Fuel type                                             |
| Gear_Type     | Object        | Transmission type (Manual / Automatic)                |
| Condition     | Object        | Vehicle condition (New / Used)                        |
| Mileage       | Integer       | Distance traveled (km)                                |
| Region        | Object        | Region where the car is listed                        |
| Price         | Object        | Car selling price in SAR                              |
| Negotiable    | Boolean       | Whether the price is negotiable                       |

# Models
The following models were trained and compared in this project:

- Linear Regression
- KNN Regression
- Decision Tree Regression
- Random Forest Regression
- Extreme Gradient Boost (XGBoost)

Models were evaluated using the following metrics:

- Root Mean Square Error (RMSE)
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)
- R-Squared (R²)

RMSE was used as the primary evaluation metric as it reflects the model's price prediction error.

# Project Output
The final XGBoost model after hyperparameter tuning using RandomSearchCV achieved the following results:
| **RMSE**      | **MAE**       | **MAPE**      | **MAPE**      |
| ------------- | ------------- | --------------| --------------|
| 36546.576091  | 13502.975586  | 	0.169580	  | 	0.817393    |

# Tableau Dashboard
https://public.tableau.com/app/profile/rivaldo.nugradwiyanto/viz/SyarahSaudiUsedCarPriceAnalysis/Dashboard1?publish=yes
