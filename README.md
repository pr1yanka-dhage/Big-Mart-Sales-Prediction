# 🛒 BigMart Sales Prediction

## 📖 Overview

This project focuses on predicting **Item Outlet Sales** for a retail dataset using **XGBoost Regressor**. The dataset contains details about items, outlets, and sales, and the goal is to build a machine learning model that can accurately forecast sales.

---

## ⚡ Features of the Project

* ✅ Data Cleaning and Preprocessing

  * Handling missing values in `Item_Weight` and `Outlet_Size`
  * Resolving inconsistent labels in `Item_Fat_Content`
  * Label encoding for categorical variables
* 📊 Data Analysis and Visualization

  * Distribution plots for Item Weight, Visibility, MRP, and Sales
  * Count plots for categorical variables like Item Type, Outlet Size, etc.
* 🤖 Model Training

  * Train-test split (80/20)
  * Model trained using **XGBRegressor**
* 📈 Model Evaluation

  * R² Score for training and testing sets

---

## 📂 Dataset

* **Train.csv** – Dataset with 8523 rows and 12 columns
* Columns include:

  * `Item_Identifier`
  * `Item_Weight`
  * `Item_Fat_Content`
  * `Item_Visibility`
  * `Item_Type`
  * `Item_MRP`
  * `Outlet_Identifier`
  * `Outlet_Establishment_Year`
  * `Outlet_Size`
  * `Outlet_Location_Type`
  * `Outlet_Type`
  * `Item_Outlet_Sales` (target variable)

---

## 🚀 Workflow

1. **Data Preprocessing**

   * Filled missing `Item_Weight` with mean
   * Filled missing `Outlet_Size` using mode grouped by `Outlet_Type`
   * Cleaned and standardized `Item_Fat_Content`
   * Encoded categorical features

2. **Exploratory Data Analysis (EDA)**

   * Plotted distributions and counts for key variables
   * Identified patterns in item and outlet characteristics

3. **Model Training**

   * Split data: 80% training, 20% testing
   * Trained **XGBoost Regressor** with default parameters

4. **Model Evaluation**

   * Training R² Score: **0.81** ✅
   * Testing R² Score: **0.21** ⚠️ (indicates overfitting)

---

## 📦 Dependencies

* 🐍 Python 3.x
* 📊 Pandas, NumPy
* 🎨 Matplotlib, Seaborn
* 🤖 scikit-learn
* ⚡ XGBoost

Install them via:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost
```

---

## 📈 Results & Observations

* The model performs well on training data but shows **overfitting** on test data.
* Future improvements can include:

  * Hyperparameter tuning
  * Feature engineering (e.g., interaction terms)
  * Trying other algorithms like Random Forest, Gradient Boosting, or LightGBM

---

## 📝 Notes

This project demonstrates a full pipeline from **data preprocessing** → **EDA** → **modeling** → **evaluation** for sales prediction in a retail context. 🚀
