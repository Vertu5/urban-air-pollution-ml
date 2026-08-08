# 🌍 Urban Air Pollution ML

*Read this document in other languages: [Français 🇫🇷](README.fr.md)*

[![Language: R](https://img.shields.io/badge/Language-R-blue.svg)](https://www.r-project.org/)
[![Topic: Machine Learning](https://img.shields.io/badge/Topic-Machine%20Learning-orange.svg)]()
[![Domain: Spatio--Temporal](https://img.shields.io/badge/Domain-Spatio--Temporal-green.svg)]()

A comprehensive **Spatio-Temporal Machine Learning Pipeline** developed to predict the concentration of hazardous PM2.5 particles across various African cities.

---

## 📌 Problem Formulation & Objectives

Air pollution is a major global health issue. The World Health Organization (WHO) estimates that 4.2 million people die every year as a result of exposure to outdoor air pollution. The most dangerous particles are PM2.5 (diameter < 2.5 micrometers), which can penetrate deep into the lungs and bloodstream.

**The core challenge:** Predict PM2.5 concentrations for different African cities using a combination of sparse ground-based air quality sensors, weather data, and satellite imagery.

---

## 🗺️ Understanding the Input Data

Real-world sensor data is notoriously noisy and incomplete. Our dataset includes:
1. **Ground Sensors Data:** Historical pollution levels with severe missing gaps.
2. **Meteorological Data:** Wind speed, temperature, humidity.
3. **Satellite Data:** Wide-area geographic and atmospheric readings.

---

## 🚀 Key Improvements & Architecture

### 1. Data Imputation & Cleaning
Because of extreme sparsity in the time-series data, advanced statistical imputation strategies were implemented to intelligently reconstruct missing values before modeling.

### 2. Spatio-Temporal Alignment
Fusing localized ground sensor readings with wide-area satellite meteorological data through sophisticated feature engineering and temporal matching.

### 3. Statistical Learning Models
Training and comparing non-linear regression models (such as Random Forests and Gradient Boosting) in R to forecast PM2.5 levels effectively.

---

## 📊 Visualizations & Output Analysis

### 1. Data Exploration & Statistics
![Data Exploration](fig1.png)
*Initial data exploration highlighting the statistical distributions and the challenge of missing values across cities.*

### 2. Geospatial Trends
![Geospatial Analysis](fig2.png)
*Analysis of the target variable and its relationship with meteorological covariates.*

### 3. Predictive Performance
![Results Evaluation](fig3.png)
*Final model evaluation, showcasing predictive performance and feature importance.*

---

## 📂 Repository Structure

```
urban-air-pollution-ml/
│
├── README.md                           # Project documentation (English)
├── README.fr.md                        # Documentation du projet (Français)
├── PML_Project_Notebook.ipynb          # Main R Notebook containing the pipeline
│
├── Train.csv                           # Training dataset
├── Test.csv                            # Testing dataset
├── final_imputing.csv                  # Intermediary clean data
│
└── fig1.png, fig2.png, fig3.png        # Visualization exports
```

---

## ⚡ Quick Start

### 1. Prerequisites
You will need a working **R environment** (or Jupyter Notebook with an R kernel installed) to run the code.

### 2. Execution
Open the `PML_Project_Notebook.ipynb` in Jupyter Notebook, JupyterLab, or VS Code (with R extensions) and execute the cells sequentially to reproduce the data imputation and model training.

---

## 👨‍💻 Author
**NDINGA OBA Olivier Vertu**
