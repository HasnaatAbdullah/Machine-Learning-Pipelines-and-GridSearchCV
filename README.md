# Machine Learning Pipelines and GridSearchCV

In this project, I worked on building, optimizing, and evaluating machine learning pipelines using **Scikit-Learn**.  
I implemented **GridSearchCV** for hyperparameter tuning with cross-validation and learned how to streamline data preprocessing, model training, and evaluation into a single, reproducible pipeline.

---

## **Objectives**

After completing this project, I was able to:

- Build and evaluate a **machine learning pipeline**.
- Implement **GridSearchCV** for hyperparameter tuning with cross-validation.
- Train and optimize a **complex classification pipeline** using real-world data.
- Extract **feature importances** from a trained pipeline.
- Apply consistent preprocessing on both **training** and **test** datasets.

---

## **Project Overview**

This project demonstrates how to use the **Pipeline** class from **Scikit-Learn** to automate machine learning workflows.  
A pipeline is a sequence of data transformers ending with a final estimator.  
Using pipelines ensures that all data transformations applied during training are also applied during testing and prediction.

### **Key Features**
- Building pipelines for **KNN Classification**.
- Using **GridSearchCV** to tune hyperparameters.
- Training and evaluating models with **cross-validation**.
- Building a **Random Forest** pipeline using **real-world data**.
- Extracting and visualizing **feature importances**.

---

## **Technologies Used**
- Python 3
- NumPy
- Pandas
- Scikit-Learn
- Matplotlib / Seaborn (for visualization)

---

## **Requirements**

Create a file named **requirements.txt** and add the following:

```txt
numpy
pandas
scikit-learn
matplotlib
seaborn
