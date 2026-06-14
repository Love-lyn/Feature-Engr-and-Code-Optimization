# Feature-Engr-and-Code-Optimization
Data Science Internship Task

# House Price Prediction: Feature Engineering & Model Optimization

## Project Overview

This project was completed as part of the Week 6 task of the AnalystLab Africa Data Science Internship Program.

The goal was to improve the predictive performance of a machine learning model through:

- Feature Engineering
- Feature Transformation
- Feature Selection
- Hyperparameter Tuning
- Cross-Validation
- Performance Evaluation

The project uses the House Prices Dataset to predict property prices based on various housing characteristics.

---

## Dataset

House Prices Dataset

Source:
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data

The dataset contains information about:

- House area
- Bedrooms
- Bathrooms
- Parking spaces
- Furnishing status
- Property amenities
- House prices

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Project Workflow

### 1. Data Preparation

- Loaded and inspected dataset
- Checked for missing values
- Converted categorical variables into numerical format
- Encoded binary features

### 2. Feature Engineering

The following features were created:

#### Total Rooms

Combines bedrooms and bathrooms to better represent house capacity.

#### Area Per Bedroom

Measures average space available per bedroom.

#### Amenity Score

Aggregates multiple amenities into a single feature.

---

### 3. Feature Transformation

Applied:

- Binary Encoding
- One-Hot Encoding
- Standardization

These transformations prepared the dataset for machine learning.

---

### 4. Feature Selection

Feature relevance was evaluated using:

- Correlation Analysis
- Random Forest Feature Importance

Important predictors were identified and analyzed before model training.

---

### 5. Model Development

Model used:

- Random Forest Regressor

A baseline model was trained and evaluated before optimization.

---

### 6. Model Optimization

Hyperparameter tuning was performed using:

- Grid Search
- 5-Fold Cross Validation

Parameters such as:

- Number of estimators
- Maximum depth
- Minimum samples split

were optimized to improve model performance.

---

### 7. Evaluation Metrics

The model was evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

Performance was compared before and after optimization.

---

## Visualizations

The project includes:

- Correlation Heatmap
- Feature Importance Chart
- Cross-Validation Results
- Model Performance Comparison

---

## Key Insights

- Property area was one of the strongest predictors of house price.
- Feature engineering improved the model's ability to learn meaningful patterns.
- Combining amenities into an Amenity Score simplified feature representation.
- Hyperparameter tuning improved overall model performance.
- Cross-validation confirmed model robustness.

---

## Project Structure
