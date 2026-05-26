# Custom ML Classifier – Comparative Model Analysis

A machine learning project that benchmarks KNN, LDA, and Logistic Regression across three datasets, then engineers a new classification model that outperforms all three baselines — achieving **92% accuracy** across the 3 trained datasets. 

Built as part of a research program with **Lumiere Education**.

---

## Project Overview

The goal of this project was to rigorously evaluate classical classification algorithms on multiple datasets, understand their statistical strengths and weaknesses, and use those insights to engineer a superior custom model.

Rather than simply picking the best off-the-shelf model, this project involved understanding *why* each model performs the way it does and using that knowledge to build something that classifies better

---

## Results Summary

| Model | Dataset 1 | Dataset 2 | Dataset 3 | Average |
|---|---|---|---|---|
| KNN | — | — | — | **90.9%** |
| Logistic Regression | — | — | — | **91.1%** |
| LDA | — | — | — | **91.3%** |
| **Custom Model** | — | — | — | **91.5%** |

> The custom model outperformed all three baselines, with LDA being the strongest at 91.3%. All four models were evaluated consistently across the same three datasets.


---

## Tools & Technologies

- **Python** – core implementation
- **scikit-learn** – model training, cross-validation, evaluation
- **pandas / NumPy** – data manipulation
- **matplotlib / seaborn** – visualization
- **[any other libraries used]**

---

## Methodology

### 1. Dataset Preparation
- 3 common datasets - IRIS, Wine and Titanic dataset were downloaded from kaggle and verified. 

### 2. Baseline Models

**K-Nearest Neighbors (KNN)**
- Good classification, just less reliable for smaller datasets. 
- Average accuracy: 90.9%

**Logistic Regression**
- Hard to create model function however works really well for classification
- Average accuracy: 91.1%

**Linear Discriminant Analysis (LDA)**
- Best-performing baseline at 91.3% average accuracy
- Assumes Gaussian class distributions; works well when good separation is possible

### 3. Custom Model
- Custom model combined techniques of all 3 models using an S fold cross-validation configuration and utilized the spatial proximity values


---

## Key Findings

- LDA outperformed KNN and Logistic Regression across all three datasets
- The primary weakness of the baseline models was [e.g. overfitting, assumption violations]
- The custom model addressed these gaps by [approach], outperforming the best baseline by 0.5%

---

## Program

Completed through **Lumiere Education** undergraduate research program  
Mentor - Devin Johnson

---

## Contact

**Aryan Mahindroo**  
[linkedin.com/in/aryan-mahindroo-1ba085295](https://www.linkedin.com/in/aryan-mahindroo-1ba085295)
