# 📈 Multiple Linear Regression: From Scratch to 3D Visualization

A hands-on Machine Learning project that demonstrates how **Multiple Linear Regression** works under the hood using the **Ordinary Least Squares (OLS)** method and compares the implementation with Scikit-Learn's `LinearRegression`.

The repository also includes an interactive **3D visualization of the regression plane**, providing an intuitive understanding of how linear models fit multidimensional data.

---

## 🚀 Project Highlights

* ✅ Multiple Linear Regression using Scikit-Learn
* ✅ Custom Linear Regression implementation from scratch
* ✅ Ordinary Least Squares (OLS) using the Normal Equation
* ✅ Matrix-based coefficient estimation with NumPy
* ✅ Performance evaluation using R² Score, MAE, and MSE
* ✅ Interactive 3D Regression Plane Visualization using Plotly
* ✅ Understanding coefficients and intercept mathematically

---

## 🧠 Mathematical Foundation

### Normal Equation

$$
\beta = (X^T X)^{-1} X^T y
$$

Where:

* $X$ = Feature Matrix
* $y$ = Target Vector
* $\beta$ = Model Parameters (Weights)

### Prediction Equation

$$
\hat{y} = \beta_0 + \beta_1x_1 + \beta_2x_2 + \cdots + \beta_nx_n
$$

---

## 📂 Repository Structure

```text
.
├── 01_Multiple_Linear_Regression_From_Scratch_Using_OLS.ipynb
├── 02_Visualizing_Multiple_Linear_Regression_in_3D.ipynb
└── README.md
```

---

## 🛠️ Tech Stack

| Technology   | Usage                        |
| ------------ | ---------------------------- |
| Python       | Programming Language         |
| NumPy        | Matrix Computations          |
| Pandas       | Data Manipulation            |
| Scikit-Learn | Machine Learning             |
| Plotly       | Interactive 3D Visualization |

---

## ⚙️ Core OLS Implementation

```python
X_train = np.insert(X_train,0,1,axis=1)

betas = np.linalg.inv(
    np.dot(X_train.T,X_train)
).dot(X_train.T).dot(y_train)

self.intercept_ = betas[0]
self.coef_ = betas[1:]
```

---

## 📊 Model Evaluation

```python
print("MAE", mean_absolute_error(y_test,y_pred))
print("MSE", mean_squared_error(y_test,y_pred))
print("R2 Score", r2_score(y_test,y_pred))
```

Metrics Used:

* R² Score
* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)

---

## 📈 3D Regression Plane

The project visualizes:

* Feature 1
* Feature 2
* Target Variable
* Learned Regression Plane

```python
z_final = lr.predict(final).reshape(10,10)

fig.add_trace(
    go.Surface(
        x=x,
        y=y,
        z=z_final
    )
)
```

---

## 🎯 Learning Outcomes

* Understanding Multiple Linear Regression mathematically
* Implementing OLS from scratch
* Working with matrix operations
* Comparing custom implementation with Scikit-Learn
* Visualizing regression planes in 3D
* Evaluating model performance

---

## 🔥 Key Takeaway

Most developers can use:

```python
LinearRegression().fit(X, y)
```

This project focuses on understanding **what happens behind that single line of code.**

---

## 👨‍💻 Author

**Raj**
B.Tech CSE (AI & ML)

⭐ If you found this project useful, consider giving the repository a star.
