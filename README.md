
---

## ☀️ **Week 2 – Solar Energy Prediction (Model Training & Accuracy Check)**

### 👨‍💻 Internship Theme: *Energy (Prediction)*

This milestone continues from **Week 1** and focuses on **splitting data, training models, predicting outputs, and checking accuracy**.
The goal is to build an accurate solar radiation (GHI) prediction model using both historical and updated datasets.

---

## 🧩 **Project Overview**

| Phase                   | Description                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **Dataset Preparation** | Merged the 2016 solar dataset (`SolarPrediction.csv`) with real NSRDB datasets (2023 & 2024). |
| **Feature Engineering** | Extracted Month, Day, Hour, and calculated Daylight Hours for better learning.                |
| **Data Splitting**      | Divided into training (80%) and testing (20%) datasets.                                       |
| **Model Training**      | Trained an **XGBoost Regressor** to predict solar radiation.                                  |
| **Model Evaluation**    | Calculated **R² Score** and **MAE** to verify model performance.                              |
| **Model Saving**        | Exported model and scaler for later use in Week 3 (Streamlit App).                            |

---

> **Note:** This Week 2 project extends the *Random Forest (Rainforest) model* developed in Week 1 by incorporating new NSRDB datasets (2023–2024) and optimizing it using XGBoost for improved accuracy and sustainability insights.

## 🗂️ **Files Included**

| File Name                         | Description                                                    |
| --------------------------------- | -------------------------------------------------------------- |
| **SolarPrediction.csv**           | Original dataset used in Week 1 (2016).                        |
| **904327_32.72_-117.17_2023.csv** | NSRDB dataset for 2023 (raw weather + solar data).             |
| **904327_32.72_-117.17_2024.csv** | NSRDB dataset for 2024 (raw weather + solar data).             |
| **SolarPrediction_Updated.csv**   | Combined dataset (2016 + 2023 + 2024) used for model training. |
| **week2_model.ipynb**             | Jupyter Notebook with preprocessing, training, and evaluation. |
| **week2_best_model.pkl**          | Trained **XGBoost model** for predictions.                     |
| **week2_scaler.pkl**              | Saved **StandardScaler** for input normalization.              |

---

## 📊 Results

Two machine learning models were trained and compared on the merged dataset (2023–2024):

| Model | R² Score | MAE |
|--------|-----------|------|
| Random Forest (Rainforest) | **0.9348** | 31.70 |
| XGBoost | **0.9171** | 45.05 |

> **Note:** Although the Random Forest (Rainforest) model achieved slightly higher accuracy, the **XGBoost model** was selected for deployment in Week 3 due to its **faster inference speed, lighter memory usage**, and **better suitability for real-time solar energy prediction** in a Streamlit app.

## 🧠 **Technologies Used**

* Python 🐍
* Pandas, NumPy, Matplotlib
* Scikit-learn
* XGBoost
* Joblib

---

## 🌍 **Sustainability & Green Skills**

This project supports **SDG 7 – Affordable and Clean Energy**.
By accurately predicting solar energy availability, this model promotes:

* Better **renewable energy utilization**
* **Reduced carbon footprint**
* Improved energy **planning & management**

It aligns with **green skill development** goals — a key priority for companies investing in sustainable technologies.

---

## 🪄 **How to Run**

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/Week2-Solar-Prediction.git
   ```
2. Install required dependencies:

   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib joblib
   ```
3. Open Jupyter Notebook:

   ```bash
   jupyter notebook week2_model.ipynb
   ```
4. Run all cells to:

   * Merge datasets
   * Preprocess data
   * Train and evaluate the model
   * Save `.pkl` model and scaler files

---

## 🔗 **Previous Work**

This Week 2 project builds upon
👉 [Week 1 – Solar Prediction](https://github.com/kanwaljeet295/Week1-Solar-Prediction)

---

## ✨ **Future Scope**

* Develop a **Streamlit web app** for solar prediction (Week 3).
* Integrate with **real-time weather APIs**.
* Deploy as a **smart renewable energy tool** for public use.

---

## 💚 **Author**

**Kanwaljeet Singh**
🎓 *B.Tech – Electronics and Communication Engineering (ECE)*
🤖 AI/ML Internship – *Energy Prediction & Sustainability Track*
📍 India

---
