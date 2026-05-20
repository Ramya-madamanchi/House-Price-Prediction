# House Price Prediction using Linear Regression

## 📌 Project Overview
This project focuses on predicting house prices using a Linear Regression model. The model learns relationships between key housing features like living area, overall quality, garage capacity, basement size, number of rooms, and lot area to estimate the final sale price.

---

## 📊 Dataset
A synthetic housing dataset with 300 records was used for this project. It includes important numerical features such as:
- Overall quality of the house
- Living area size
- Garage capacity
- Basement area
- Year built
- Number of bathrooms
- Number of bedrooms
- Lot area

The target variable is **SalePrice**, which represents the final house price.

---

## ⚙️ Workflow
The project follows a standard machine learning pipeline:

1. Loading and understanding the dataset  
2. Performing basic exploratory data analysis (EDA)  
3. Selecting relevant features  
4. Splitting data into training and testing sets  
5. Training a Linear Regression model  
6. Making predictions on test data  
7. Evaluating model performance  
8. Visualizing results using graphs

---

## 🧠 Model Used
- Linear Regression (Scikit-learn)

---

## 📏 Evaluation Metrics
The model was evaluated using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help understand how close the predicted values are to the actual house prices.

---

## 📈 Key Insight
Among all features, **GrLivArea (living area)** showed the strongest relationship with house price, indicating that larger houses tend to have higher prices.

---

## 🛠️ Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

