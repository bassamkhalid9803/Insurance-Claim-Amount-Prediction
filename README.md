# Medical Insurance Claim Prediction

This project uses a Linear Regression model to predict **medical insurance charges** based on personal and lifestyle attributes using the **Medical Cost Personal Dataset**.

## Objective

To estimate the **medical insurance claim amount** for an individual using demographic and health-related information such as age, sex, BMI, number of children, smoking status, and region.

## Dataset

- **Source**: [Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- **Filename**: `insurance.csv`
- **Features**:
  - `age`: Age of primary beneficiary
  - `sex`: Gender
  - `bmi`: Body mass index
  - `children`: Number of dependents
  - `smoker`: Smoking status
  - `region`: Residential region
  - `charges`: **Target variable** – medical charges billed by health insurance

## Approach

- Loaded and explored the dataset
- Encoded categorical variables using one-hot encoding
- Trained a **Linear Regression** model to predict insurance `charges`
- Visualized the impact of:
  - **Age** on charges
  - **BMI** on charges
  - **Smoking status** on charges
- Evaluated the model using:
  - **Mean Absolute Error (MAE)**
  - **Root Mean Squared Error (RMSE)**


## Model Evaluation

| Metric | Value |
|--------|--------|
| MAE    | 4181.19 |
| RMSE   | 5796.28 |


## Visualizations

- **Age vs Charges** – Older individuals tend to have higher charges
- **BMI vs Charges** – Higher BMI may correlate with increased charges
- **Smoker vs Charges** – Smokers pay significantly more in charges


## Tools & Libraries

- Python (Pandas, NumPy)
- Scikit-learn
- Matplotlib, Seaborn


