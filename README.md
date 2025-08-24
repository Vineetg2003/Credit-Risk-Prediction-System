# 💳 Credit-Risk-Prediction-System

A machine learning project to predict the likelihood of loan default based on borrower information.  
This system helps financial institutions assess credit risk more effectively.

---

## 📂 Project Structure

Credit-Risk-Prediction-System/
│── data/           # Dataset (raw and processed)
│── notebooks/      # Jupyter notebooks for EDA & experiments
│── src/            # Source code (models, preprocessing, configs)
│── models/         # Saved trained models
│── results/        # Evaluation results, plots, metrics
│── README.md       # Project documentation in markdown

---

## 🚀 Usage

1. **Open Notebooks**  
   Explore the dataset, preprocessing steps, and model training inside the `notebooks/` folder.  

2. **Modify Configurations**  
   Update parameters in `src/config.py` to experiment with different models and hyperparameters.  

3. **Training**  
   Run the training scripts in `src/` to build models. Saved models will appear in the `models/` directory.  

4. **Evaluation**  
   Results and metrics will be stored in the `results/` folder.  

---

## 📊 Results

- **Best-performing model:** *(Fill in once tested, e.g., XGBoost with 0.89 ROC-AUC)*  
- **Key Insights:**  
  - Borrowers with **high Debt-to-Income (DTI) ratio** are more likely to default.  
  - **Low credit score** significantly increases default risk.  
  - **Longer loan terms** show higher probability of default.  

---

## 📌 Future Work

- Deploy the model with **Streamlit** or **Flask** for real-time predictions.  
- Experiment with **deep learning models** (RNNs/transformers for tabular data).  
- Improve interpretability using **SHAP** and **LIME**.  

---

## ⚙️ Requirements

- Python 3.8+
- Jupyter Notebook
- pandas, numpy, scikit-learn, matplotlib, seaborn
- xgboost / lightgbm

Install dependencies:
```bash
pip install -r requirements.txt
