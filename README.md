# Dataset-using-Multiple-Linear-Regression
## Project Overview

This project implements Multiple Linear Regression using Python and Machine Learning. It uses the Sample Superstore dataset to predict Sales based on multiple independent variables.

## Objective

To predict Sales using Quantity, Discount, and Profit with the help of Multiple Linear Regression.

## Dataset

Dataset Name: Sample - Superstore.csv

The dataset contains sales-related information.

### Variables Used

**Independent Variables (X):**
- Quantity
- Discount
- Profit

**Dependent Variable (Y):**
- Sales

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Project Workflow

1. Import Required Libraries
2. Load the Dataset
3. Data Exploration
4. Check Missing Values
5. Select Independent and Dependent Variables
6. Split the Dataset into Training and Testing Data
7. Create Multiple Linear Regression Model
8. Train the Model
9. Calculate Coefficients and Intercept
10. Predict Sales
11. Compare Actual and Predicted Values
12. Evaluate Model Performance using MAE and R² Score
13. Visualize the Results

## Machine Learning Algorithm

Multiple Linear Regression is a supervised machine learning algorithm used to predict a dependent variable based on two or more independent variables.

### Regression Equation

Y = b0 + b1X1 + b2X2 + b3X3

Where:
- Y = Sales
- X1 = Quantity
- X2 = Discount
- X3 = Profit
- b0 = Intercept
- b1, b2, b3 = Coefficients

## Model Evaluation

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- R² Score

## How to Run the Project

1. Clone or download the repository.
2. Install the required libraries.
3. Place the dataset in the same folder as the notebook.
4. Open the Jupyter Notebook.
5. Run all cells sequentially.

### Install Libraries

```bash
pip install pandas scikit-learn matplotlib notebook
```

## Expected Output

- Data analysis results
- Training and testing data
- Regression coefficients and intercept
- Predicted Sales values
- Actual vs Predicted Sales comparison
- MAE and R² Score
- Regression prediction visualization

## Conclusion

This project demonstrates how Multiple Linear Regression can be used to predict Sales using Quantity, Discount, and Profit. The model is trained and evaluated using the Sample Superstore dataset.
