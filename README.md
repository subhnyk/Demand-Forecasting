# Demand Forecasting App

A machine learning-based demand forecasting application built with Python, XGBoost, and Streamlit.

## Project Overview

This project predicts product demand based on key business features such as:

- Price
- Discount
- Inventory Level
- Promotion
- Competitor Pricing
- Category

The trained XGBoost model is integrated into a Streamlit web application where users can enter product information and receive a predicted demand value.

## Features

- Interactive Streamlit user interface
- XGBoost-based demand prediction
- Category encoding using saved label encoders
- User-friendly input controls
- Real-time demand prediction
- Jupyter notebooks for analysis and machine learning workflow

## Project Structure

```text
demand-forecasting/
│
├── app.py
├── analysis.ipynb
├── ML(1).ipynb
├── requirements.txt
├── README.md
├── .gitignore
│
└── models/
    ├── xgboost_demand_model.pkl
    └── label_encoders.pkl
```

> Note: The trained model and encoder files are required by `app.py`. If they are not included in the GitHub repository, they must be provided separately or downloaded through an appropriate model-storage solution.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Streamlit
- Jupyter Notebook

## Model

The project uses **XGBoost** for demand prediction.

The Streamlit application loads the trained model and label encoders using Python's `pickle` module.

The prediction pipeline takes the following inputs:

```text
Price
Discount
Inventory Level
Promotion
Competitor Pricing
Category
```

The categorical `Category` value is transformed using the saved label encoder before being passed to the model.

## Installation

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd demand-forecasting
```

### 2. Create a virtual environment

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Run the Application

Start the Streamlit application with:

```bash
streamlit run app.py
```

The application will open in your browser.

## How to Use

1. Open the Streamlit application.
2. Enter the product price.
3. Enter the discount percentage.
4. Enter the inventory level.
5. Select whether a promotion is active.
6. Enter the competitor price.
7. Select the product category.
8. Click **Predict Demand**.
9. The application displays the predicted demand.

## Notebooks

### `analysis.ipynb`

Contains the data analysis and exploratory work performed on the demand forecasting dataset.

### `ML(1).ipynb`

Contains the machine learning workflow used for developing the demand forecasting model.

## Dataset

The project uses a demand forecasting dataset containing product/business features used to train the model.

For repository size and data-management reasons, large datasets should generally not be committed directly to GitHub.

## Model Files

The application expects these trained artifacts:

```text
xgboost_demand_model.pkl
label_encoders.pkl
```

These files are loaded by `app.py` when the application starts.

## Future Improvements

- Add model evaluation metrics to the Streamlit interface
- Add demand trend visualizations
- Add batch prediction using CSV uploads
- Add inventory optimization recommendations
- Add model performance monitoring
- Deploy the application using Streamlit Community Cloud or another hosting platform
- Store large datasets and model artifacts using dedicated storage

## Author

**Sunil Nayak**

B.Tech Student | Data Science & Machine Learning

## License

This project is intended for educational and portfolio purposes.
