# Purchase Prediction Using Logistic Regression

This repository contains a mini machine learning project developed for the **CCS4340** module. The project focuses on predicting whether a user will purchase a product using the **Logistic Regression** algorithm.

## 📌 Project Overview

A digital marketing company runs advertisements for products on social media platforms and wants to predict whether a user will purchase a product based on user information collected from previous ad campaigns.

Since the final outcome has only two possible classes (**Purchase** or **No Purchase**), Logistic Regression is used as the machine learning model.

## 🎯 Project Objectives

* Train a Logistic Regression model using the Social Network Ads dataset
* Predict whether a user will purchase a product
* Display the probability of purchase
* Evaluate model performance using:

  * Accuracy Score
  * Confusion Matrix
* Test the model using new user data

## 📊 Dataset Description

The dataset contains information about users who were shown advertisements and whether they purchased the product.

### Input Features

| Feature         | Description             |
| --------------- | ----------------------- |
| Age             | Age of the user         |
| EstimatedSalary | Estimated yearly salary |

### Target Variable

| Variable  | Description                      |
| --------- | -------------------------------- |
| Purchased | 1 = Purchased, 0 = Not Purchased |

## 🛠 Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## 📂 Repository Contents

* `Purchase_Prediction_LogisticRegression.ipynb` — Main notebook file
* `README.md` — Project documentation

## 🤖 Machine Learning Algorithm

This project uses the **Logistic Regression** classification algorithm.
The model predicts the probability that a user will purchase the product based on age and estimated salary.

## ▶️ How to Run

1. Install Python and Jupyter Notebook
2. Install required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Open the notebook file
4. Run all cells sequentially

## 📈 Expected Outcome

The model predicts whether a user is likely to purchase a product and helps marketing companies make better advertising decisions.

