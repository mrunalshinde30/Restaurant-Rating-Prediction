# Restaurant Rating Prediction

## Project Overview

This project aims to predict the aggregate rating of restaurants using Machine Learning techniques. The dataset contains information about restaurants such as location, pricing, voting patterns, and other attributes. A Linear Regression model was trained to estimate restaurant ratings based on selected features.

---

## Objective

Build a regression model capable of predicting restaurant aggregate ratings and analyze the factors that influence ratings.

---

## Dataset Information

The dataset contains 9,551 restaurant records and 21 features, including:

* Restaurant ID
* Restaurant Name
* Country Code
* City
* Cuisines
* Average Cost for Two
* Price Range
* Votes
* Aggregate Rating
* Online Delivery Availability
* Table Booking Availability

---

## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Checked for missing values.
3. Handled missing values in the **Cuisines** column.
4. Selected relevant features for model training.
5. Split the dataset into training and testing sets.

---

## Features Used

The following features were used for prediction:

* Country Code
* Average Cost for Two
* Price Range
* Votes

Target Variable:

* Aggregate Rating

---

## Machine Learning Model

**Algorithm:** Linear Regression

The model was trained using Scikit-Learn's Linear Regression implementation.

---

## Model Evaluation

Evaluation Metrics:

* Mean Squared Error (MSE): 1.706
* R² Score: 0.2503

---

## Key Findings

* Price Range showed the strongest influence on restaurant ratings among the selected features.
* Votes also had a positive impact on predicted ratings.
* The model achieved moderate predictive performance.
* Additional features and advanced algorithms may further improve accuracy.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Jupyter Notebook

---

## Project Structure

Restaurant-Rating-Prediction/

├── Restaurant_Rating_Prediction.ipynb

├── Dataset.csv

└── README.md

---

## Future Improvements

* Use additional features such as cuisines, city, and delivery options.
* Apply feature engineering techniques.
* Compare multiple regression algorithms.
* Improve model performance through hyperparameter tuning.

