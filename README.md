# E-commerce Customer Spending Prediction — Linear Regression 🛒

A machine learning project that predicts a customer's **yearly amount spent** on an e-commerce platform based on their behavior, using linear regression. The project covers exploratory visualization, model training, evaluation with regression metrics, and residual diagnostics to validate the model's assumptions.

## 📌 Overview

An e-commerce company wants to understand what drives customer spending and whether it can be predicted from behavioral data. Using metrics like time spent on the app, time on the website, average session length, and length of membership, this project builds a model that predicts each customer's yearly spending — and identifies **which factors matter most**.

A key business question it answers: **should the company focus on its app or its website?**

## 🛠️ Tools & Libraries

- **Python**
- **Pandas** — data loading and manipulation
- **Seaborn & Matplotlib** — data visualization
- **scikit-learn** — model building and evaluation
- **SciPy** — residual normality diagnostics (Q-Q plot)

## 📂 Dataset

The dataset (`Ecommerce Customers.csv`) contains 500 customers with the following columns:

| Column | Description |
|---|---|
| Email | Customer email (identifier, not used) |
| Address | Mailing address (identifier, not used) |
| Avatar | Avatar color (identifier, not used) |
| Avg. Session Length | Average length of in-store style sessions |
| Time on App | Minutes spent on the mobile app |
| Time on Website | Minutes spent on the website |
| Length of Membership | How many years the person has been a member |
| Yearly Amount Spent | Total spent per year — the **target** |

## 🔍 Workflow

1. **Data loading & inspection** — loaded the CSV and reviewed structure with `.info()` and `.describe()`
2. **Exploratory visualization** — used `jointplot` (scatter, KDE, and hex), `pairplot`, and `lmplot` to explore relationships between each feature and yearly spending
3. **Feature/target selection** — selected the four numeric behavioral features as inputs (X) and `Yearly Amount Spent` as the target (y)
4. **Train/test split** — split the data 70% train / 30% test with `train_test_split`
5. **Model training** — trained a `LinearRegression` model
6. **Coefficient analysis** — examined the model's coefficients to see how much each feature influences spending
7. **Prediction** — generated predictions on the test set
8. **Evaluation** — measured performance using MAE, MSE, RMSE, and R²
9. **Residual diagnostics** — plotted predicted vs. actual values, examined the distribution of residuals, and used a Q-Q plot to check whether the residuals are normally distributed (validating a key assumption of linear regression)

## 📈 Evaluation Metrics Used

- **MAE (Mean Absolute Error)** — the average dollar amount the predictions are off by
- **MSE (Mean Squared Error)** — average squared error, penalizing larger errors more heavily
- **RMSE (Root Mean Squared Error)** — error expressed in the original units (dollars), easy to interpret
- **R² (R-squared)** — the proportion of variation in spending explained by the model (closer to 1 is better)

## 🔬 Model Diagnostics

Beyond raw metrics, the project checks whether the model is statistically sound:
- **Predicted vs. Actual scatter** — points near a diagonal line indicate accurate predictions
- **Residual distribution** — residuals (actual − predicted) should center around zero
- **Q-Q plot** — residuals should follow the straight line if they are normally distributed, confirming a core linear regression assumption holds


## 📝 Key Takeaways

This project demonstrates a full linear regression workflow — from exploratory visualization through model training, evaluation with proper regression metrics, and residual diagnostics that go beyond accuracy to validate the model's underlying assumptions. The coefficient analysis turns the model into an interpretable business tool, revealing which customer behaviors most strongly drive yearly spending.

*Created as part of my data analytics & machine learning portfolio.*
