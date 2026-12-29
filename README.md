# Analysis-and-Classification-of-Solar-System-Objects
Analysis and clustering of Solar System objects from sol_objects.ods in Python. Includes data cleaning, standardization, K-Means (elbow method &amp; ARI), hierarchical clustering (dendrogram), and an outline for supervised classification with LDA and SVC.
# Analysis and Classification of Solar System Objects (`sol_objects.ods`)

This project performs exploratory data analysis, clustering, and classification preparation on astronomical objects from the `sol_objects.ods` dataset, using unsupervised and supervised machine learning techniques in Python.

## Project Overview

The workflow implemented in the notebook covers the following stages:

1. **Data Loading & Exploration**: Reading the `sol_objects.ods` file and performing an initial review of the available numerical and categorical variables.
2. **Preprocessing & Data Cleaning**:
   - Handling missing values or outliers.
   - Standardizing numerical features so that all variables contribute equally to distance metrics.
3. **K-Means Clustering**:
   - Selecting the optimal number of clusters ($k$) using the **elbow method** (evaluating inertia).
   - Evaluating clustering quality using the **Adjusted Rand Index (ARI)**.
4. **Hierarchical Clustering**:
   - Building and visualizing a **dendrogram** to analyze the hierarchical structure and similarity among solar system objects.
5. **Linear Discriminant Analysis (LDA) & Classification (SVC)** *(sections outlined in the notebook introduction)*:
   - Class projection and separation using LDA.
   - Training and evaluating a Support Vector Classifier (`SVC`).

## Technologies & Libraries

The project is built in Python and uses the standard data science ecosystem:

- **Data Manipulation**: `pandas`, `numpy`, `odfpy` (for reading `.ods` files).
- **Visualization**: `matplotlib`, `seaborn`, `scipy` (dendrogram).
- **Machine Learning**: `scikit-learn` (data scaling, `KMeans`, `adjusted_rand_score`, `LinearDiscriminantAnalysis`, `SVC`).

## Repository Structure

```text
├── sol_objects.ods          # Input dataset
├── analisis_objetos.ipynb   # Main notebook with code and results
└── README.md                # Project documentation
