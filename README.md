# 🏠 House Price Prediction

A machine learning project that predicts house prices based on features like area, bedrooms, bathrooms, and more.

## 📊 Dataset
- 545 houses with 13 features
- Source: [Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)

## 🔧 What I did
1. Loaded and explored the dataset
2. Cleaned the data — converted text columns to numbers
3. Visualized price distribution, area vs price, bedrooms vs price
4. Built and compared machine learning models
5. Saved the best model using pickle

## 📈 Results
| Model | R2 Score | MAE |
|-------|----------|-----|
| Linear Regression | 0.649 | 979,680 |
| Random Forest | 0.613 | 1,024,081 |

✅ Linear Regression performed best on this dataset

## 🛠️ Technologies used
- Python
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

## 🚀 How to run
1. Clone this repository
2. Install requirements: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Open `analysis.ipynb` in VS Code
4. Run all cells from top to bottom

## 👤 Author
Yehia Khaled Salem — Computer Engineering & Data Science student at Ain Shams University
