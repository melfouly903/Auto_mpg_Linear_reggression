# Car MPG Prediction using Linear Regression

This project predicts the **Miles Per Gallon (MPG)** of cars using a linear regression model. The dataset includes various car features such as horsepower, displacement, weight, cylinders, and more.

---

## 📝 Dataset

- Features include:
  - `cylinders`
  - `displacement`
  - `horsepower`
  - `weight`
  - `acceleration`
  - `model year`
  - `origin`
  - `car name` (dropped during modeling)
- Target:
  - `mpg` (miles per gallon)

---

## ⚙️ Data Preprocessing

- Missing values in `horsepower` were handled by filling with **mean**.
- The `car_name` column was dropped since it's non-numeric.
- Added new features:
  - `car_age` = 2025 - `model year`
  - Optional: `hp_per_disp` = `horsepower` / `displacement`
- Categorical variables (if any) were encoded for regression.

---

## 🧮 Modeling

- **Algorithm:** Linear Regression (using `sklearn`)
- **Train-Test Split:** 80% train, 20% test
- **Evaluation Metrics:**
  - Mean Absolute Error (MAE): `1.87`
  - R² Score: `0.888`

---

## 📊 Visualization

1. **Actual vs Predicted MPG**
2. **Residuals vs Predicted**
3. **Histogram of Prediction Errors**

These visualizations help evaluate model performance and check for patterns in errors.

---

## 💻 Usage

1. Clone the repository:
```bash
git clone <your-repo-url>
