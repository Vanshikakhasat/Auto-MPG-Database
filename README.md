# 🚗 Auto MPG Regression Analysis using Machine Learning

## 📌 Project Overview
This project focuses on analyzing the famous **Auto MPG dataset (UCI Machine Learning Repository)** and building a **Machine Learning model to predict fuel efficiency (mpg)** of cars based on various physical and technical features.

The project includes:
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering (one-hot encoding)
- Outlier detection and removal
- Linear Regression model training
- Model evaluation and interpretation

---

## 📊 Dataset Information

- **Source:** UCI Machine Learning Repository
- **Dataset Name:** Auto MPG Dataset
- **Total Samples:** 398 cars (after cleaning: 392 usable samples)
- **Target Variable:** mpg (Miles per gallon)

### Features:
- cylinders
- displacement
- horsepower
- weight
- acceleration
- model_year
- origin (USA / Europe / Japan)
- car_name (identifier)

---

## ⚙️ Technologies Used

- Python 🐍
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- ucimlrepo

---

## 🔍 Data Preprocessing

- Handled missing values (horsepower column)
- Removed null rows (6 entries)
- Converted categorical feature `origin` into numerical format using **One-Hot Encoding**
- Removed outliers using IQR-based filtering

---

## 📈 Exploratory Data Analysis (EDA)

Key insights:
- Heavier cars generally have lower fuel efficiency
- Higher horsepower reduces mpg
- Japanese cars show higher average mileage compared to USA and Europe
- Strong correlation observed between:
  - weight & mpg (negative correlation)
  - displacement & mpg (negative correlation)
  - model_year & mpg (positive correlation)

---

## 🤖 Model Used

### Linear Regression

Two models were trained:
1. With full dataset
2. After removing outliers

---

## 📊 Model Performance

### Before Outlier Removal:
- Training R² Score: ~0.82
- Testing R² Score: ~0.82

### After Outlier Removal:
- Training R² Score: ~0.83
- Testing R² Score: ~0.86

✔ Outlier removal improved generalization performance

---

## 🧠 Key Learnings

- Impact of multicollinearity in regression
- Importance of data preprocessing in ML pipelines
- Effect of outliers on model performance
- Real-world regression modeling workflow

---

## 📌 Future Improvements

- Try advanced models (Random Forest, XGBoost)
- Feature selection techniques
- Cross-validation
- Hyperparameter tuning
- Deploy as a small web app

---

## 👩‍💻 Author

**Vanshika Maheshwari**  
B.Tech Mathematics and Computing  


---

## ⭐ If you like this project

Give this repository a ⭐ and feel free to explore or contribute!
