# RAINFALL-PREDICTION-USING-MACHINE-LEARNING
# 🌧 Rainfall Prediction Using Machine Learning  

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)  
![Flask](https://img.shields.io/badge/Flask-2.0+-black?logo=flask)  
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-CatBoost-orange)  
![License](https://img.shields.io/badge/License-MIT-green)  
![Status](https://img.shields.io/badge/Status-Active-success)  

## 📌 Overview  
The **Rainfall Prediction System** is a **machine learning web application** that forecasts whether it will rain tomorrow based on various **meteorological parameters**.  
It uses **CatBoost Classifier** trained on **Australian Bureau of Meteorology data**, delivering accurate results via a **Flask-powered web interface**.  

This project benefits:  
- 🌾 **Farmers** for irrigation planning  
- 🚚 **Transportation** for weather-related route decisions  
- 🏙 **Urban planners** for infrastructure management  
- 👨‍👩‍👧 **General public** for day-to-day planning  

---

## 🎯 Features  
✅ Predicts rainfall based on weather parameters  
✅ Clean & mobile-friendly web interface  
✅ Fast and accurate predictions (AUC = 0.89)  
✅ Interactive result pages for **Rainy** & **Sunny** forecasts  
✅ Easily deployable on cloud platforms  

---

## 🖼 Screenshots  

### **1. Home Page**
![Home Page](screenshots/home.png)

### **2. Prediction Form**
![Prediction Form](screenshots/form.png)

### **3. Rainy Prediction**
![Rainy Prediction](screenshots/rainy.png)

### **4. Sunny Prediction**
![Sunny Prediction](screenshots/sunny.png)

---

## ⚙️ Technologies Used  

**Programming Languages**  
- Python 3.8+  
- HTML, CSS, JavaScript  

**Libraries & Frameworks**  
- CatBoost, Scikit-learn  
- Pandas, NumPy  
- Flask (Backend)  
- Matplotlib, Seaborn (Visualization)  
- Pickle (Model storage)  

**Development Tools**  
- Jupyter Notebook  
- PyCharm  
- Git & GitHub  

---

## 📂 Dataset  
- **Source:** Australian Bureau of Meteorology  
- **Size:** ~145,460 rows × 23 columns  
- **Time Period:** 2013-2023  
- **Target Variable:** `RainTomorrow` (Yes/No)  

---

## 📊 Model Performance  

| Metric       | Score |
|--------------|-------|
| Accuracy     | 0.88  |
| Precision    | 0.87  |
| Recall       | 0.89  |
| F1-Score     | 0.88  |
| ROC-AUC      | 0.89  |

---

## 🚀 Getting Started  

### 1️⃣ Clone the Repository  
```bash
git clone https://github.com/yourusername/rainfall-prediction.git
cd rainfall-prediction
