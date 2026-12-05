# Machine Learning and Regression Analysis

A collection of machine learning experiments focused on data preprocessing, statistical analysis, regression algorithms, regularization, and model optimization using Python and NumPy.

## Project Overview

This project explores fundamental machine learning algorithms through practical implementations on real-world datasets. It emphasizes understanding mathematical foundations, implementing algorithms from scratch, and evaluating model performance.

## Key Features

- Exploratory data analysis (EDA)
- Data cleaning and feature normalization
- Outlier detection using the interquartile range (IQR)
- Logistic regression from scratch
- Ordinary Least Squares (OLS)
- Linear and Ridge regression
- Lasso and Elastic Net regularization
- Gradient descent optimization
- Hyperparameter tuning
- Random, Zero, and Xavier weight initialization
- Convergence and stopping criteria analysis
- Model performance visualization

## Project Structure

| File | Description |
|---|---|
| `01_data_preprocessing.ipynb` | Data cleaning, normalization, exploratory analysis, and outlier detection |
| `02_model_optimization.ipynb` | Logistic regression, learning rate optimization, and classification evaluation |
| `03_linear_ridge_regression.ipynb` | OLS, linear regression, and Ridge regularization |
| `04_weight_initialization.ipynb` | Weight initialization, convergence analysis, and Elastic Net regression |
| `optimization_weights.pkl` | Saved model weights |
| `regression_weights.pkl` | Saved regression weights |
| `initialization_weights.pkl` | Saved model parameters |

## Datasets

The experiments utilize multiple real-world datasets:

- Penguins Dataset
- Red and White Wine Quality Datasets
- Country-wise Emissions Dataset
- Diamond Dataset
- Epicurious Recipe Dataset

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- Pickle

## Model Evaluation

The project evaluates machine learning performance through:

- Classification accuracy
- Mean Squared Error (MSE)
- R² score
- Training loss and convergence analysis
- Regularization parameter comparison
- Model generalization analysis

## Key Findings

- Feature normalization improves training stability.
- Learning rate and iteration count influence model convergence.
- Ridge regularization improves stability when features are correlated.
- Xavier initialization demonstrated favorable convergence in the initialization experiments.
- Elastic Net combines L1 and L2 regularization to balance feature selection and coefficient shrinkage.
- Gradient-based stopping can reduce unnecessary computation.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/ishalraut28/machine-learning-regression-analysis.git
cd machine-learning-regression-analysis
```

Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

## Reproducibility

The notebooks were originally developed in Google Colab. The datasets must be obtained separately, and dataset paths and model weight filenames may require adjustments before execution.

## Applications

- Predictive analytics
- Statistical modeling
- Classification systems
- Data-driven decision-making
- Machine learning model optimization
