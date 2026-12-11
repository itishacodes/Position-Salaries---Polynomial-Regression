# Position Salary Prediction: Polynomial Regression

A Polynomial Regression model that estimates employee salary from position level. Because salary does not grow linearly with level, a polynomial model is used to capture the non-linear relationship.

## Objective

Build a Polynomial Regression model (degree 3) to predict salary from position level, and show why a non-linear model is needed for this data.

## Dataset

- **Source:** [Kaggle: Position Salaries](https://www.kaggle.com/datasets/akram24/position-salaries)
- **Input feature:** `Level` (position level, 1 to 10)
- **Target variable:** `Salary`
- **Size:** 10 records, one per position

## Methodology

### 1. Data Understanding
Loaded the dataset and identified `Level` as the input feature and `Salary` as the target.

### 2. Preprocessing
- Checked for missing values.
- Split the data into 80% training and 20% testing sets.

### 3. Model Development
- Transformed `Level` into polynomial features (degree 3) using `PolynomialFeatures`.
- Trained a `LinearRegression` model on the transformed features.

### 4. Evaluation
- Evaluated with Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² score.
- Visualized the fit by plotting the polynomial curve over the original data points.

## Results

| Metric | Value |
|---|---|
| MAE | `<your value>` |
| MSE | `<your value>` |
| R² | `<your value>` |

<!-- Add your plot: ![Polynomial Regression Fit](./polynomial_fit.png) -->

**Observations**
- The polynomial curve follows the relatively flat salaries at lower levels and the steep rise at the senior levels (roughly levels 8 to 10).
- A straight line cannot follow this shape and would underfit, leading to large errors at the higher levels.
- Predictions are only reliable for interpolation within the observed range of levels 1 to 10.

## Limitations

- **Very small dataset:** with only 10 records, an 80/20 split leaves just 2 test points, so test metrics are noisy and should not be over-interpreted.
- **Overfitting risk:** a degree-3 polynomial fitted to so few points can follow the data closely without generalizing well.
- **No extrapolation:** polynomial models can behave unpredictably outside the training range, so levels beyond 10 should not be predicted with this model.

## Future Work

- Compare polynomial degrees (for example 2 to 5) and choose the degree using cross-validation instead of a single split.
- Compare against Linear Regression and a tree-based model on the same data.
- Add regularization (Ridge) to reduce overfitting at higher degrees.

## Tech Stack

Python, pandas, NumPy, scikit-learn, Matplotlib

## How to Run

```bash
git clone <repository-url>
cd <repository-folder>
pip install pandas numpy scikit-learn matplotlib
jupyter notebook
```

Download the dataset from the Kaggle link above and place it in the project folder before running the notebook.
