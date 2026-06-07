# 🏠 House Price Prediction

A machine learning project that predicts house prices using Linear Regression and Gradient Boosting, built with Python in a Jupyter Notebook.

## ✨ Features
- Loads and preprocesses a house price dataset
- Performs exploratory data analysis (EDA) and visualisation
- Trains and compares **Linear Regression** vs **Gradient Boosting** models
- Evaluates performance using metrics like R², MAE, RMSE
- Generates insightful visualisations

## 📊 Dataset
The dataset (`House Price Prediction Dataset.csv`) includes property features such as:
- Square footage, number of bedrooms/bathrooms
- Location, age of property, and other influencing factors

## 🧠 Models Evaluated
| Model | Description |
|-------|-------------|
| **Linear Regression** | Baseline model assuming linear relationship |
| **Gradient Boosting** | Ensemble method that builds trees sequentially |

## 📈 Visualisations
The notebook produces several plots (saved as PNG files in the repo):
- `price_distribution.png` – distribution of target house prices
- `actual_vs_predicted.png` – compares predicted vs actual prices
- `residual_plot.png` – checks model errors
- `correlation_heatmap.png` – feature correlations
- `feature_importance.png` – most important predictors (for Gradient Boosting)
- `scatter_plots.png` – pairwise feature relationships

## 🛠️ Installation
```bash
# Clone the repository
git clone https://github.com/SaraSehar/house-price-prediction.git
cd house-price-prediction

# (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
