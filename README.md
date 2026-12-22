# Melbourne Housing Price Prediction

An end-to-end machine learning project exploring regression techniques to predict Melbourne housing prices. Developed as part of COPS Summer of Code (CSOC), IIT (BHU) Varanasi.

## Project Overview

The project explores the complete regression workflow, from data exploration and preprocessing to model implementation and evaluation.

Three approaches to Linear Regression are explored:

- **Pure Python:** Manual implementation using Python loops and gradient descent.
- **NumPy:** Vectorised implementation using NumPy for efficient computation and gradient descent.
- **Scikit-learn:** Regression using the built-in `LinearRegression` estimator.

## Key Concepts

- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Handling missing values
- Categorical feature encoding
- Feature scaling and engineering
- Linear Regression and Gradient Descent
- Log transformation
- Model evaluation using R², MAE and RMSE

## Repository Structure

| File | Description |
|---|---|
| `Data preprocessing.ipynb` | Data exploration, cleaning and feature engineering |
| `Part1.ipynb` | Pure Python implementation |
| `Part2.ipynb` | NumPy implementation |
| `Part 3(Final Attempt).ipynb` | Scikit-learn implementation |
| `Report_level1.pdf` | Project report and analysis |

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Running the Project

1. Clone this repository.
2. Install the required dependencies.
3. Obtain the original Melbourne Housing dataset (`melb_data.csv`) and place it in the project directory.
4. Run `Data preprocessing.ipynb` to generate the processed datasets.
5. Run the respective model notebooks.

**Note:** The dataset CSV files are not currently included in this repository.

## Acknowledgement

Developed as part of COPS Summer of Code (CSOC), organised by COPS, IIT (BHU) Varanasi.
