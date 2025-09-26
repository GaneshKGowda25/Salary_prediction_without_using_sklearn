# 💼 Salary Prediction using Linear Regression (from Scratch, No Sklearn!)

Welcome to **Salary Prediction** 👩‍💻👨‍💻!  
This project predicts an employee’s **salary based on years of experience** using **Linear Regression implemented from scratch** (without using scikit-learn).  

The goal was to understand the **mathematics behind machine learning** — especially **gradient descent** and how regression works under the hood — rather than just using libraries.

---

## ✨ Features
- 📂 Load and preprocess a dataset (`Salary_dataset.csv`)
- 🔍 Perform **Exploratory Data Analysis (EDA)**
- ✏️ Implement **Linear Regression from scratch**
  - Gradient Descent algorithm for optimization
  - Weight & bias updates
- 📈 Visualize **actual vs predicted salaries**
- 📊 Evaluate the model with:
  - Mean Squared Error (MSE)
  - R² Score
- 🧪 Test the model with **custom input** (years of experience)

---

## 📊 Dataset
The dataset contains:
- **Experience in Years** (`experience_in_years`)
- **Salary** (`salary`)

Example:

| experience_in_years | salary   |
|----------------------|----------|
| 1.2                 | 39344.0  |
| 2.1                 | 43526.0  |
| 5.3                 | 81364.0  |
| 9.0                 | 116970.0 |

---

## 🛠️ Tech Stack
- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Seaborn**
- Implemented in **Google Colab**

---

## 🚀 How It Works
1. **Split dataset** into train & test
2. **Run gradient descent** to find optimal weight (`w`) and bias (`b`)
3. **Predict salaries** based on the learned regression line
4. **Evaluate accuracy** using MSE & R² Score
5. **Visualize results** (scatter plots & regression line)
6. **Test with custom input** to estimate salary

---

## 📉 Results
- **Weight (w):** ~9469.27  
- **Bias (b):** ~24320.47  
- **MSE:** ~27,336,916  
- **R² Score:** ~0.95 (Excellent Fit ✅)
---


## 🧑‍🏫 Learning Outcome
This project helped in:
- Understanding **gradient descent math** step-by-step
- Learning to **implement ML models manually**
- Strengthening concepts of **EDA and model evaluation**

---

## 🤝 Contributing
Pull requests are welcome!  
If you have ideas for improving the model, adding more evaluation metrics, or making the project cooler — feel free to contribute 🎉


---

## 📌 To-Do / Future Work
- Add **multiple linear regression** (Salary vs Experience + Other Factors)  
- Deploy the model with **Streamlit / Flask** for a web-based demo  
- Compare with **sklearn implementation** for validation  

---

## 🏆 Final Note
> This project proves that you don’t always need fancy libraries to start with ML.  
> Sometimes, the best way to learn is by **building from scratch** ✨

---

