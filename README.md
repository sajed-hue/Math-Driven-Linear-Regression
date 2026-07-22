# Math-Driven Linear Regression from Scratch

A clean, educational implementation of **simple linear regression using NumPy and batch gradient descent**. The project develops the model directly from its mathematical equations, evaluates its behavior, visualizes convergence, and validates the learned parameters against the closed-form least-squares solution.

## Project Preview

The notebook begins with synthetic data generated from the relationship:

```text
y = 4 + 3x + noise
```

It then learns an approximation of the same relationship:

```text
ŷ = θ₀ + θ₁x
```

No machine-learning training library is used. The optimization logic, prediction function, MSE calculation, gradient updates, and R² metric are implemented directly.

## Why This Project Matters

Linear regression is one of the clearest ways to understand the mathematical foundations of machine learning. This project demonstrates how:

- A model can be represented using matrices.
- A loss function measures prediction error.
- Gradients indicate how parameters should change.
- A learning rate controls the size of each update.
- Repeated optimization produces a fitted model.
- Evaluation metrics and visualizations verify model quality.

## Notebook Contents

| Section | Description |
|---|---|
| Environment Setup | Imports NumPy and Matplotlib and fixes the random seed. |
| Synthetic Data | Generates a known linear relationship with controlled noise. |
| Design Matrix | Adds the bias column required for the intercept. |
| Prediction | Implements the matrix equation `X @ theta`. |
| Cost Function | Implements Mean Squared Error from scratch. |
| Gradient Descent | Derives and implements batch gradient descent. |
| Training | Learns the intercept and slope. |
| Convergence | Plots MSE across iterations. |
| Evaluation | Reports MSE and R². |
| Visualization | Displays the fitted regression line. |
| Validation | Compares gradient descent with the normal equation. |
| New Predictions | Uses the trained model on unseen feature values. |
| Sanity Checks | Runs assertions to validate the implementation. |
| Interpretation | Explains results, limitations, and possible extensions. |

## Mathematical Foundation

### Linear Model

For one feature:

```text
ŷ = θ₀ + θ₁x
```

In matrix form:

```text
ŷ = Xθ
```

### Mean Squared Error

```text
MSE = (1/m) Σ(yᵢ - ŷᵢ)²
```

### Gradient

```text
∇J(θ) = (1/m) Xᵀ(Xθ - y)
```

### Parameter Update

```text
θ := θ - α∇J(θ)
```

where `α` is the learning rate.

## Repository Structure

```text
.
├── Math_Driven_Linear_Regression.ipynb
└── README.md
```

## Requirements

- Python 3.10+
- NumPy
- Matplotlib
- Jupyter Notebook or JupyterLab

Install the required packages:

```bash
pip install numpy matplotlib notebook
```

## How to Run

### Option 1: Jupyter Notebook

```bash
jupyter notebook Math_Driven_Linear_Regression.ipynb
```

### Option 2: JupyterLab

```bash
jupyter lab Math_Driven_Linear_Regression.ipynb
```

### Option 3: VS Code

1. Install the Python and Jupyter extensions.
2. Open `Math_Driven_Linear_Regression.ipynb`.
3. Select a Python kernel.
4. Choose **Run All**.

## Expected Results

Because the data is generated from `y = 4 + 3x + noise`, the trained parameters should be close to:

- Intercept: approximately `4.5`
- Slope: approximately `3.0`

The intercept is expected to be near `4.5`, rather than exactly `4.0`, because the random noise is sampled from `[0, 1)` and therefore has an average contribution near `0.5`.

The notebook should also show:

- A steadily decreasing MSE curve.
- An R² score close to `1.0`.
- A fitted line that closely follows the observed points.
- Very small differences between gradient descent and the closed-form solution.

## Implementation Highlights

- Fully vectorized NumPy operations.
- Clear function names and type hints.
- Detailed docstrings.
- Input validation inside gradient descent.
- Cost history for convergence analysis.
- Reproducible results through a fixed random seed.
- Executed outputs stored in the notebook for GitHub viewing.
- Assertions that verify key mathematical expectations.

## Limitations

This repository is designed as a mathematical learning project, not a production forecasting system. It uses a single synthetic feature, limited noise, and no train/test split. These decisions keep the focus on understanding the algorithm itself.

## Future Improvements

Potential extensions include:

- Multiple linear regression.
- Feature scaling.
- Train/test evaluation.
- Stochastic or mini-batch gradient descent.
- Learning-rate comparison experiments.
- Additional metrics such as MAE and RMSE.
- Comparison with scikit-learn.
- Real-world dataset integration.

## Learning Outcomes

After reviewing this project, a learner should be able to explain:

1. Why an intercept requires a bias column.
2. How matrix multiplication produces predictions.
3. Why MSE is useful for regression.
4. How the gradient is used to update parameters.
5. Why the learning rate affects convergence.
6. How MSE and R² describe model quality.
7. Why gradient descent and least squares should agree for this convex problem.


## Author

**Sajed Kittanh**

## License

This project is available for educational and portfolio use. Add a formal license file if the repository will be distributed or reused publicly.

---

Built as a math-first machine-learning exercise to make the behavior of linear regression transparent and reproducible.
# Math-Driven-Linear-Regression
