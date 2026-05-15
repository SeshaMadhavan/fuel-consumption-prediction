# 🚗 Vehicle Fuel Consumption Prediction

Predicting vehicle fuel efficiency (MPG) from engine and vehicle parameters using supervised machine learning.

## 📊 Results

| Model             | MAE   | R² Score |
|-------------------|-------|----------|
| Linear Regression | 2.42  | 0.79     |
| Random Forest     | 1.72  | **0.89** |

Random Forest outperforms Linear Regression — achieving **89% variance explained** with an average prediction error of just **1.72 MPG**.

## 📌 Problem Statement

Given a vehicle's technical specifications (engine size, horsepower, weight, etc.), predict its fuel efficiency in miles per gallon (MPG). This has real-world applications in automotive design, emission analysis, and consumer decision-making.

## 📁 Dataset

- **Source:** [UCI Auto MPG Dataset](https://archive.ics.uci.edu/ml/datasets/auto+mpg)
- **Size:** 398 vehicles (1970s–80s)
- **Features:** Cylinders, Displacement, Horsepower, Weight, Acceleration, Model Year, Origin
- **Target:** MPG (Miles Per Gallon)

## 🔍 Project Workflow

1. **Data Loading** — fetched directly from UCI ML Repository
2. **Data Cleaning** — handled 6 missing Horsepower values, dropped irrelevant Car_Name column
3. **Exploratory Data Analysis** — correlation heatmap, MPG distribution, Horsepower vs MPG scatter
4. **Modeling** — trained Linear Regression and Random Forest Regressor
5. **Evaluation** — compared models using MAE and R² on 20% held-out test set

## 📈 Visualizations

### MPG Distribution
![MPG Distribution](images/mpg_distribution.png)

### Correlation Heatmap
![Heatmap](images/correlation_heatmap.png)

### Actual vs Predicted (Random Forest)
![Actual vs Predicted](images/actual_vs_predicted.png)

## 🛠️ Tech Stack

- Python 3
- Pandas & NumPy — data manipulation
- Scikit-learn — machine learning models
- Matplotlib & Seaborn — visualizations
- Google Colab — development environment

## ▶️ How to Run

1. Open `fuel_consumption_prediction.ipynb` in Google Colab
2. Run all cells in order
3. All outputs and visualizations will generate automatically

## 💡 Key Insights

- **Weight** is the strongest negative predictor of MPG — heavier cars consume more fuel
- **Model Year** positively correlates with MPG — newer cars are more fuel efficient
- Random Forest captures non-linear feature interactions that Linear Regression misses
