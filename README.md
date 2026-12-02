# CMP6202 – Women's Clothing Recommendation Prediction

## Project Overview

This project was developed for the CMP6202 Machine Learning module. It uses supervised machine learning classification to predict whether customers recommend women's clothing products.

## Dataset

**Dataset:** Women's E-Commerce Clothing Reviews&#x20;

**Source:** [https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews)

**Target variable:** `Recommended IND`

The dataset contains customer reviews, product information, ratings and recommendation decisions.&#x20;

## Selected Features

- Age
- Division Name
- Department Name
- Class Name

## Classification Models

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Balanced Random Forest
5. Balanced Logistic Regression

## Evaluation

Models were evaluated using Accuracy, Macro F1-score, Precision and Recall. Hyperparameter tuning and cross-validation were also explored.

## Repository Contents

- `CMP6202_project (2).ipynb` – Complete notebook containing data cleaning, exploratory data analysis, preprocessing, model development and evaluation.
- `README.md` – Project overview and instructions.

## Requirements

Python 3 and the following libraries:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## How to Run

1. Download the notebook from this repository.
2. Download the dataset from the Kaggle source link above.
3. Open Google Colab: [https://colab.research.google.com/](https://colab.research.google.com/)
4. Upload the notebook and the dataset CSV file.
5. Check that the dataset file path in the notebook is correct.
6. Run all notebook cells in order.
7. Review the analysis, model training and evaluation results.

## Project Purpose

The project investigates how customer age and clothing product categories can be used to predict recommendation decisions and examines the effect of class imbalance on classification performance.
