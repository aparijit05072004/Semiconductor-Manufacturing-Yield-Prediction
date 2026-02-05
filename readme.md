# Semiconductor Manufacturing Yield Prediction (Capstone Project 2)

## 📌 Project Overview
This repository contains **Capstone Project 2**, completed as part of the **Corizo Industrial Training / Internship Program**. The project focuses on building a **machine learning–based classification system** to predict **Pass/Fail yield outcomes** in a **semiconductor manufacturing process** using high-dimensional sensor data.

Modern semiconductor manufacturing generates hundreds of sensor signals per production entity. However, not all signals contribute meaningfully to yield prediction. This project applies **data analysis, feature engineering, and multiple supervised learning models** to identify critical signals and build an optimized predictive model.

---

## 🎯 Problem Statement
In semiconductor manufacturing:
- Thousands of sensor signals are collected at different process stages
- Many signals are redundant, irrelevant, or noisy
- Engineers need to identify **key features** that influence yield failures

The objective is to:
- Predict whether a production entity will **Pass (-1)** or **Fail (1)**
- Reduce dimensionality and noise
- Improve process understanding and downstream yield

---

## 📂 Dataset Description
- **Dataset name:** `sensor-data.csv`
- **Shape:** 1567 rows × 592 columns
- **Features:** 591 sensor/process measurement signals
- **Target column:**
  - `-1` → Pass
  - `1` → Fail
- Each row represents one production entity at a specific test timestamp

---

## 🧠 Project Objectives
- Explore and understand high-dimensional industrial sensor data
- Perform robust **data cleansing and preprocessing**
- Analyze feature relevance and statistical patterns
- Address **class imbalance** using SMOTE
- Train, tune, and compare multiple ML models
- Select and save the best-performing model

---

## 🛠️ Tech Stack & Tools
- **Language:** Python
- **Environment:** Google Colab / Jupyter Notebook
- **Libraries Used:**
  - NumPy, Pandas
  - Matplotlib, Seaborn
  - Scikit-learn
  - Imbalanced-learn (SMOTE)
  - Joblib / Pickle (Model saving)

---

## 🔄 Project Workflow

### 1️⃣ Data Import & Exploration
- Dataset loading and inspection
- Shape, data types, and missing value analysis

### 2️⃣ Data Cleansing
- Missing value treatment
- Dropping irrelevant or constant features
- Logical and functional assumptions applied

### 3️⃣ Exploratory Data Analysis (EDA)
- Statistical summary of features
- **Univariate analysis:** Distribution of individual features
- **Bivariate analysis:** Feature vs target relationships
- **Multivariate analysis:** Correlation and dimensional insights

### 4️⃣ Data Preprocessing
- Separation of predictors and target variable
- Handling class imbalance using **SMOTE**
- Train-test split
- Feature standardization
- Statistical comparison between train, test, and original data

### 5️⃣ Model Training & Evaluation
The following supervised learning models were implemented:
- **Logistic Regression**
- **Support Vector Machine (SVM)**
- **Random Forest Classifier**
- **Naive Bayes**

For each model:
- Cross-validation applied
- Hyperparameter tuning using **GridSearchCV**
- Performance evaluated using:
  - Accuracy
  - Precision, Recall, F1-score
  - Classification report

### 6️⃣ Model Comparison & Selection
- Comparison of training and testing accuracy across models
- Selection of the **best-performing model** based on generalization performance
- Model persistence for future inference

### 7️⃣ Conclusion & Insights
- Identification of key contributing features
- Impact of dimensionality reduction and balancing techniques
- Business and process-level implications for semiconductor manufacturing

---

## 📊 Key Results
- Successfully handled high-dimensional industrial data
- Improved prediction accuracy using feature selection and tuning
- Balanced dataset significantly improved minority-class detection
- Random Forest / SVM achieved superior performance compared to baseline models

---

## 💾 Saved Model
The final selected model is saved and can be reused for:
- Future yield prediction
- Integration into production monitoring systems

---

## 🚀 How to Run the Project
1. Clone this repository:
```bash
git clone https://github.com/your-username/your-repo-name.git
```
2. Open the notebook in **Google Colab** or **Jupyter Notebook**
3. Install required dependencies (if needed)
4. Run all cells sequentially

---

## 📁 Repository Structure
```
├── Capstone2.ipynb
├── sensor-data.csv
├── saved_model.pkl
├── README.md
```

---

## 📌 Learning Outcomes
- Practical experience with **industrial ML datasets**
- Hands-on exposure to **feature selection and dimensionality challenges**
- End-to-end ML pipeline development
- Model optimization and evaluation skills

---

## 👤 Author
**Aparijit Chakraborty**  
Machine Learning | Data Science | Industrial Analytics

---

## 📜 License
This project is for **academic and educational purposes** only.

---

⭐ *If you find this project useful, feel free to star the repository!*

