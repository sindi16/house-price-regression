# 🏠 House Price Prediction in Tirana Using Machine Learning

## 📖 Overview

This project develops a machine learning model to predict residential property prices in Tirana, Albania. The project follows a complete machine learning pipeline, starting from raw real-estate data and ending with trained regression models capable of estimating property prices.

The workflow includes:

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Geographic Validation
- Outlier Detection
- Data Visualization
- Model Training
- Model Evaluation
- Cross Validation

---

## 🎯 Project Objective

The objective of this project is to accurately predict house prices using property characteristics, location information, and apartment features.

---

## 📂 Dataset

The dataset contains property listings with features such as:

| Feature | Description |
|----------|------------|
| property_area | Property size in square meters |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| balconies | Number of balconies |
| kitchens | Number of kitchens |
| living_rooms | Number of living rooms |
| floor | Floor number |
| elevator | Elevator availability |
| furnishing | Furnishing status |
| has_parking | Parking availability |
| lat | Latitude |
| lng | Longitude |
| address | Property address |
| city | Property city |
| price_eur | Property price in Euros |

---

## 🔍 Exploratory Data Analysis (EDA)

Several exploratory analyses were performed to better understand the dataset:

- Dataset dimensions and data types
- Descriptive statistics
- Missing value analysis
- Correlation analysis
- Distribution analysis
- Outlier detection
- Geographic visualization

### Key Findings

- Property prices are heavily right-skewed.
- Most apartments fall between €30,000 and €1,000,000.
- Bedrooms and bathrooms have moderate positive correlations with price.
- Geographic location strongly influences property value.

---

## 🧹 Data Preprocessing

### Column Renaming

Long JSON field names were renamed into more readable feature names.

Example:

| Original Column | Renamed Column |
|-----------------|----------------|
| main_property_property_square | property_area |
| main_property_price | price |
| main_property_location_lat | lat |
| main_property_location_lng | lng |

### Missing Value Handling

Missing values encoded as `-1` were treated as missing information and replaced with `NaN`.

Methods used:

- Median imputation
- Missing indicator columns
- Logical filling based on domain knowledge

Examples:

- Missing floor values → median floor
- Missing furnishing values → `"unknown"`
- Bedrooms and bathrooms → median values with realistic minimums

---

## 📍 Geographic Feature Engineering

To improve location awareness, distances were calculated from important landmarks in Tirana using the Haversine formula.

Landmarks include:

- Skanderbeg Square
- Blloku
- New Bazaar
- Lake Park

Generated features:

- distance_from_skanderbeg_square_km
- distance_from_blloku_km
- distance_from_new_bazaar_km
- distance_from_lake_park_km

Properties located more than 15 km from Tirana city center were removed.

---

## ⚠️ Outlier Handling

Several data-cleaning rules were applied:

### Price Filtering

- Corrected listings where prices represented €/m² instead of total price.
- Removed listings below €33,000.
- Removed listings above €1,000,000.

### Area Filtering

Properties outside the 1st–99th percentile range were removed.

This reduced noise and improved model stability.

---

## 🔧 Feature Engineering

### Parking Feature

The following features were combined:

- garage
- parking
- carport

into:

```python
has_parking
```

### Furnishing Encoding

Created binary features:

- furnishing_unfurnished
- furnishing_fully_furnished
- furnishing_partially_furnished
- furnishing_unknown

### Binary Encoding

Applied to:

- property_type
- property_status
- city

---

## 📊 Data Scaling

Features were standardized using:

```python
StandardScaler()
```

The scaler was fitted only on the training data to avoid data leakage.

---

## ✂️ Train-Test Split

The target variable (`price_eur`) was log-transformed before training:

```python
y_log = np.log1p(price_eur)
```

The dataset was split using stratified sampling based on price quantiles:

- 80% Training Data
- 20% Testing Data

This ensures all price ranges are represented in both datasets.

---

## 🤖 Machine Learning Models

The following regression models were trained and evaluated:

### Linear Regression

Baseline regression model.

### Ridge Regression

Regularized linear model that reduces overfitting.

### Random Forest Regressor

Ensemble tree-based regression model.

### XGBoost Regressor

Gradient boosting model optimized for predictive performance.

### Support Vector Regression (SVR)

Kernel-based regression algorithm.

---

## 📈 Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Metrics were calculated on both:

- Training Set
- Testing Set

This allows comparison of model performance and detection of overfitting.

---

## 🔄 Cross Validation

Cross-validation was used to ensure model performance was not dependent on a single train-test split.

Benefits:

- More reliable evaluation
- Better generalization estimates
- Reduced variance in performance metrics

---

## 🛠 Technologies Used

### Programming Language

- Python

### Data Analysis

- Pandas
- NumPy

### Data Visualization

- Matplotlib
- Seaborn
- Plotly

### Machine Learning

- Scikit-Learn
- XGBoost

### Geographic Analysis

- Haversine Distance Formula

---

## 📁 Project Structure

```text
house-price-regression/
│
├── data/
│   └── house_price.json
│
├── notebooks/
│   └── house_price_prediction.ipynb
│
├── models/
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

## 🚀 Future Improvements

Possible improvements include:

- Hyperparameter tuning using GridSearchCV
- NLP analysis of property descriptions
- Additional geographic features
- Model deployment with Flask or FastAPI
- Interactive prediction dashboard

---

## 🏆 Conclusion

This project demonstrates a complete end-to-end machine learning workflow for real-estate price prediction. By combining data cleaning, feature engineering, geographic analysis, and multiple regression algorithms, the system provides a strong foundation for predicting property prices in Tirana.