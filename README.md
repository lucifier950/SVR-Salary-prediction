# Support Vector Regression (SVR) - Salary prediction💼📈

This project implements **Support Vector Regression (SVR)** using the **Position_Salaries.csv** dataset to predict an employee's **Salary** based on their **Level**.

SVR is useful when the relationship between input and output is **non-linear**, and we want a model that can fit a smooth curve using kernels (here we use the **RBF kernel**).

---

## 📌 Problem Statement
Predict the **Salary** for a given employee **Level** using SVR.

Example:
- Level = 6.5  
- Output = 170370.0204065

---

## 📂 Dataset
File: `Position_Salaries.csv`

Columns:
- `Position` (Job role name)
- `Level` (Numerical level used as input feature)
- `Salary` (Target variable)

✅ Used in this project:
- **X = Level**
- **y = Salary**

---

## 🧠 Concepts Covered
- Loading CSV dataset using Pandas
- Feature selection (X and y)
- Feature Scaling using `StandardScaler`
- Training SVR model using `SVR(kernel="rbf")`
- Predicting a new salary value (example: Level = 6.5)
- Inverse transforming scaled predictions back to real salary values
- Visualization of SVR regression curve

---

## 🛠️ Tech Stack / Libraries
- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 📌 Files in this Repository
- `SVR (1).ipynb` → Notebook implementation
- `Position_Salaries.csv` → Dataset

---

## 🚀 How to Run

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
