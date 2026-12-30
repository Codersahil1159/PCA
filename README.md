# Principal Component Analysis (PCA)

## 📌 Project Overview

This project demonstrates **Principal Component Analysis (PCA)**, a dimensionality reduction technique used in Machine Learning to reduce the number of features while retaining as much important information as possible.

PCA transforms correlated features into a smaller set of uncorrelated variables called **Principal Components**.

The project uses a synthetic customer behavioural dataset to understand how PCA works and how it can simplify datasets.

## 🎯 Problem Statement

Datasets often contain multiple highly correlated features, redundant information and unnecessary complexity.

Working with a large number of features can:
- Increase computational cost.
- Make data visualization difficult.
- Increase model complexity.
- Introduce redundant information.

The objective is to apply PCA to reduce the number of features while preserving important information from the original dataset.

## 📊 Dataset Description

A synthetic dataset containing 300 customer records is generated using NumPy.

The dataset includes seven features:

| Feature | Description |
|---|---|
| income | Customer income |
| age | Customer age |
| spending_score | Customer spending behaviour |
| purchase_freq | Purchase frequency |
| website_time | Time spent on the website |
| discount | Customer discount behaviour |
| loyal_score | Customer loyalty score |

The dataset is designed to contain multiple correlated features representing customer behavioural patterns.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Import Libraries
Import the required Python libraries for data manipulation, visualization and PCA implementation.

### 2. Dataset Generation
Generate a synthetic customer dataset containing 300 records and seven features.

### 3. Exploratory Data Analysis (EDA)
- Examine the dataset using `head()` and `info()`.
- Understand the dataset structure.
- Analyse relationships between features.

### 4. Correlation Analysis
Create a correlation heatmap using Seaborn to identify relationships between different features.

### 5. Feature Scaling
Apply `StandardScaler()` to standardize the features before PCA.

Feature scaling is important because PCA is sensitive to differences in feature scales.

### 6. Apply PCA
Use Scikit-learn's PCA to transform the standardized dataset into principal components.

### 7. Explained Variance Ratio
Calculate the explained variance ratio to understand how much information each principal component captures.

### 8. Scree Plot
Visualize the explained variance of individual principal components to understand their contribution.

### 9. Cumulative Explained Variance
Calculate cumulative variance using NumPy's `cumsum()` to determine how much total information is retained by multiple components.

### 10. Final Dimensionality Reduction
Apply PCA with five components and transform the original seven features into five principal components:

- PC1
- PC2
- PC3
- PC4
- PC5

Store the transformed dataset in a new Pandas DataFrame.

## 🧠 Key Concepts Learned

- Principal Component Analysis (PCA)
- Dimensionality Reduction
- Feature Correlation
- Feature Standardization
- Explained Variance Ratio
- Scree Plot
- Cumulative Explained Variance
- Principal Components

## 📈 Final Outcome

Successfully implemented PCA on a synthetic customer behavioural dataset.

The original dataset containing seven features is transformed into five principal components, demonstrating how dimensionality reduction can simplify data while retaining information.

**Note:** The actual cumulative explained variance should be checked to confirm how much information the five components retain.

## 🚀 Conclusion

PCA is a useful dimensionality reduction technique that helps simplify complex datasets by transforming correlated features into uncorrelated principal components.

This project provides practical experience in feature scaling, correlation analysis, variance interpretation and dimensionality reduction using Scikit-learn.

## 👨‍💻 Author

Created as part of my Data Science and Machine Learning learning journey.
