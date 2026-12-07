# iris_flower


# Iris Flower Classification (Machine Learning)

A supervised machine learning classification pipeline predicting Iris species (*Setosa*, *Versicolor*, *Virginica*) from sepal and petal measurements using **Python**, **SQL**, and **Scikit-learn**.

## Project Workflow
1. **Data Cleaning & SQL Aggregation:** Standardized column names, verified data integrity in Pandas, and used SQL `GROUP BY` queries to compare average sepal and petal dimensions across species.
2. **Feature Visualization:** Used Seaborn pairplots to inspect class separability across morphological features.
3. **Model Benchmarking:** Built standardized `Pipeline` workflows comparing **K-Nearest Neighbors (KNN)** and **Logistic Regression**, evaluating performance via **Test Accuracy** and **Confusion Matrices**.

## Key Takeaways
* Petal length and petal width provide the strongest separation between species, cleanly isolating *Setosa* while distinguishing *Versicolor* and *Virginica* with high test accuracy.

## Tech Stack
* **Languages:** Python, SQL (SQLite)
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
