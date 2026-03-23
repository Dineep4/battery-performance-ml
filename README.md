# 🔋 Battery Performance Optimization using Machine Learning

## 📌 Project Overview
This project uses Machine Learning to predict battery efficiency based on parameters such as voltage, current, temperature, and time.

---

## ⚙️ Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## 🚀 Features
- Random Forest Regression Model
- Hyperparameter tuning using GridSearchCV
- High prediction accuracy (R² ≈ 0.99)
- Model saving using joblib
- Prediction vs Actual visualization

---

## 📂 Dataset Used
The project uses a dataset named **`dataset2.csv`**.

⚠️ **Important:**  
Any dataset used with this model must contain the following required columns:

- `Voltage_measured`
- `Current_measured`
- `Temperature_measured`
- `Current_load`
- `Voltage_load`
- `Time`
- `Efficiency (%)` (Target variable)

---

## 🧠 Innovation
This project includes a **Sensitivity Analysis Module** that:
- Analyzes each input parameter
- Suggests whether to increase or decrease values
- Helps optimize battery performance

---

## 📊 Input Features
- Voltage_measured
- Current_measured
- Temperature_measured
- Current_load
- Voltage_load
- Time

---

## 📈 Output
- Predicted Efficiency (%)
- Optimization suggestions for better performance

---

## 📁 Project Files
- `battery_performance_optimization.ipynb` → Main code
- `dataset2.csv` → Dataset
- `battery_efficiency_model.pkl` → Saved model
- `predicted_efficiency_test_data.csv` → Output results

---

## 🎯 Conclusion
The model successfully predicts battery efficiency and provides actionable insights to improve performance using AI-driven analysis.
