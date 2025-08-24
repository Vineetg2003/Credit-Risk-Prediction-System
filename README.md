# ​ Credit Risk Prediction System  

![python-shield](https://forthebadge.com/images/badges/made-with-python.svg)  
![jupyter-shield](https://img.shields.io/badge/Made%20with-Jupyter-orange?logo=jupyter)  
![ml-shield](https://img.shields.io/badge/Machine%20Learning-Credit%20Risk-blue)  

## ​ Overview  
The **Credit Risk Prediction System** is a machine learning project that predicts the likelihood of loan defaults and quantifies potential financial risks. It implements a complete **credit risk modeling pipeline** in compliance with Basel II standards, including:  

- **Probability of Default (PD)** estimation using Logistic Regression  
- **Loss Given Default (LGD)** estimation with Logistic + Linear Regression  
- **Exposure at Default (EAD)** using Linear Regression  
- **Expected Loss (EL)** calculation for overall risk quantification  
- **Scorecard generation** for practical business interpretation  
- **Population Stability Index (PSI)** for monitoring model stability on new data  

This project was built using **Python, Scikit-learn, Pandas, NumPy, and Jupyter Notebooks**, with datasets from **Lending Club (~800K loans, 2007–2015)**.  

---

## ​ Project Pipeline  

```mermaid
flowchart TD
    A[Data Collection (Lending Club Dataset)] --> B[Preprocessing & Feature Engineering]
    B --> C[Probability of Default (Logistic Regression)]
    C --> D[Scorecard Generation]
    B --> E[Loss Given Default (Logistic + Linear Regression)]
    B --> F[Exposure at Default (Linear Regression)]
    C & E & F --> G[Expected Loss Calculation]
    G --> H[Model Validation (ROC/AUC, PSI, Cutoffs)]
