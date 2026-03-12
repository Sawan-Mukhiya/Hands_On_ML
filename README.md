# Hands-on Machine Learning Project

This repository contains Jupyter notebooks demonstrating various machine learning algorithms and concepts implemented in Python using scikit-learn and other libraries.

## Overview

The project is organized into two main directories:
- `ml_algos_&_concepts/`: Contains Jupyter notebooks with ML implementations
- `data_set/`: Contains CSV datasets used in the notebooks

## Machine Learning Concepts and Algorithms

### 1. Linear Regression

#### Single Variable Linear Regression (`singleVariateLinearRegression.ipynb`)
- **Algorithm**: Simple Linear Regression
- **Concept**: Predicts a continuous output variable based on one input feature
- **Usage**: 
  - Fits a straight line to data points
  - Used for prediction of house prices and income trends
- **Datasets Used**:
  - `home_price.csv`: area → price prediction
  - `canada_per_capita_income.csv`: year → income prediction

#### Multiple Variable Linear Regression (`multiVariateLR.ipynb`)
- **Algorithm**: Multiple Linear Regression
- **Concept**: Predicts continuous output using multiple input features
- **Usage**: 
  - Handles multiple predictors simultaneously
  - Includes data preprocessing (handling missing values)
  - Demonstrates model serialization with pickle
- **Datasets Used**:
  - `multi.csv`: area, bedroom, age → price prediction

### 2. Logistic Regression

#### Binary Logistic Regression (`logistic_regression.ipynb`)
- **Algorithm**: Logistic Regression for binary classification
- **Concept**: Predicts probability of binary outcome using sigmoid function
- **Usage**: 
  - Visualizes the logistic curve
  - Used for binary classification problems
- **Datasets Used**:
  - `logistic.csv`: age → insurance purchase prediction

#### Multi-class Logistic Regression (`multi_logistic.ipynb`)
- **Algorithm**: Logistic Regression for multi-class classification
- **Concept**: Extends binary logistic regression to multiple classes
- **Usage**: 
  - Includes confusion matrix visualization
  - Applied to both digits and iris classification
- **Datasets Used**:
  - Built-in sklearn digits dataset: pixel data → digit classification (0-9)
  - Built-in sklearn iris dataset: sepal/petal measurements → flower species classification

### 3. Decision Trees (`decision_tree.ipynb`)
- **Algorithm**: Decision Tree Classifier
- **Concept**: Creates a tree-like model of decisions based on feature values
- **Usage**: 
  - Handles both categorical and numerical data
  - Includes data preprocessing with LabelEncoder
  - Applied to salary prediction and survival prediction
- **Datasets Used**:
  - `decision.csv`: company, job, degree → salary_above_100k prediction
  - `titanic.csv`: Pclass, Sex, Age, Fare → Survived prediction

### 4. Random Forest (`random_forest.ipynb`)
- **Algorithm**: Random Forest Classifier (Ensemble method)
- **Concept**: Builds multiple decision trees and combines their predictions
- **Usage**: 
  - Reduces overfitting compared to single decision trees
  - Applied to handwritten digit recognition
- **Datasets Used**:
  - Built-in sklearn digits dataset: pixel data → digit classification

### 5. Support Vector Machine (`support_vector_machine.ipynb`)
- **Algorithm**: Support Vector Classifier (SVC)
- **Concept**: Finds optimal hyperplane for separating classes in high-dimensional space
- **Usage**: 
  - Includes data visualization and correlation analysis
  - Applied to multi-class flower classification
- **Datasets Used**:
  - Built-in sklearn iris dataset: sepal/petal measurements → flower species classification

### 6. Gradient Descent (`gradient_descent.ipynb`)
- **Algorithm**: Gradient Descent (Optimization technique)
- **Concept**: Iterative optimization algorithm for finding minimum of cost function
- **Usage**: 
  - Implemented from scratch for linear regression
  - Demonstrates parameter updates and cost reduction
- **Datasets Used**:
  - Synthetic data: Simple arrays for demonstration

### 7. Data Preprocessing Techniques

#### One-Hot Encoding (`one_hot_encoding.ipynb`)
- **Concept**: Converts categorical variables into binary vectors
- **Usage**: 
  - Compares manual dummy variable creation vs sklearn OneHotEncoder
  - Shows difference between Label Encoding and One-Hot Encoding
- **Datasets Used**:
  - `one_hot_encoding.csv`: town, area → price prediction

#### Train-Test Split (`split_train.ipynb`)
- **Concept**: Divides dataset into training and testing subsets
- **Usage**: 
  - Prevents overfitting by evaluating model on unseen data
  - Demonstrates model evaluation metrics
- **Datasets Used**:
  - `split_train.csv`: mileage, age → sellprice prediction

## Dataset Descriptions

| Dataset | Columns | Purpose |
|---------|---------|---------|
| `canada_per_capita_income.csv` | year, income | Time series prediction |
| `decision.csv` | company, job, degree, salary_above_100k | Classification with categorical features |
| `home_price.csv` | area, price | Simple regression |
| `logistic.csv` | age, insurance | Binary classification |
| `multi.csv` | area, bedroom, age, price | Multiple regression |
| `one_hot_encoding.csv` | town, area, price | Categorical encoding demonstration |
| `split_train.csv` | mileage, age, sellprice | Regression with multiple features |
| `titanic.csv` | Pclass, Sex, Age, Fare, Survived (+others) | Survival prediction |

## Dependencies

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- pickle (built-in)

## Running the Notebooks

1. Ensure all dependencies are installed
2. Start Jupyter notebook server
3. Navigate to `ml_algos_&_concepts/` directory
4. Open and run individual notebooks in order

## Learning Outcomes

This project covers fundamental machine learning concepts including:
- Supervised learning algorithms (regression and classification)
- Data preprocessing techniques
- Model evaluation and validation
- Data visualization
- Model serialization
- Ensemble methods</content>
<parameter name="filePath">d:\python\Hands_on_ML\README.md