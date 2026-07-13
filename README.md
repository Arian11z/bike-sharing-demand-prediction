# 🚲 Bike Sharing Demand Prediction

Predicting the hourly count of bike rentals based on weather, seasonal, and time-related features, using several regression algorithms.

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Methodology](#methodology)
- [Results](#results)
- [Tech Stack](#tech-stack)

## 📖 Overview

This project explores the [Bike Sharing Demand](https://www.kaggle.com/c/bike-sharing-demand) dataset to build a predictive model estimating hourly bike rental demand. The workflow covers full exploratory data analysis (EDA), data cleaning, visualization, and training/comparison of multiple regression models.

**Goal:** Predict `count` — the total number of bike rentals for a given hour — using time, weather, and seasonal features.

## 🗂️ Dataset

The dataset consists of three files:

| File | Description |
|---|---|
| `train.csv` | Training data with features + target (`count`) |
| `test.csv` | Test data with features only (predictions required) |
| `sampleSubmission.csv` | Example format for submitting predictions |

### Features

| Feature | Description |
|---|---|
| `datetime` | Hourly date + timestamp |
| `season` | 1 = spring, 2 = summer, 3 = fall, 4 = winter |
| `holiday` | Whether the day is a holiday |
| `workingday` | Whether the day is neither weekend nor holiday |
| `weather` | 1 = Clear, 2 = Mist/Cloudy, 3 = Light Rain/Snow, 4 = Heavy Rain/Snow |
| `temp` | Temperature (°C) |
| `atemp` | "Feels like" temperature (°C) |
| `humidity` | Relative humidity |
| `windspeed` | Wind speed |
| `casual` | Rentals by non-registered users |
| `registered` | Rentals by registered users |
| `count` | Total rentals (**target variable**) |

## 🗃️ Project Structure

```
bike-sharing-demand-prediction/
├── data/
│   ├── raw/                  # Original, untouched data files
│   └── processed/            # Cleaned/processed data
├── notebooks/
│   └── 01_eda_and_modeling.ipynb
├── models/                   # Saved trained models
├── reports/
│   └── figures/              # Exported plots and charts
├── src/                      # Reusable helper functions
├── docs/                     # Project brief / assignment PDF
├── requirements.txt
├── .gitignore
└── README.md
```

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/USERNAME/bike-sharing-demand-prediction.git
cd bike-sharing-demand-prediction

# Create and activate a virtual environment
python3 -m venv venv
source venv/Scripts/activate      # Git Bash on Windows
# source venv/bin/activate        # Linux/Mac

# Install dependencies
pip install -r requirements.txt
```

## 🚀 Usage

```bash
jupyter notebook notebooks/01_eda_and_modeling.ipynb
```

Run all cells in order — the notebook is organized into clearly marked sections (data loading, EDA, missing values, visualization, modeling, evaluation).

## 🔬 Methodology

1. **Data Loading & Inspection** — Load `train.csv` with pandas, inspect shape, dtypes, and basic stats.
2. **Exploratory Data Analysis (EDA)** — Understand distributions, correlations, and relationships between features and target.
3. **Missing Value Detection** — Identify and handle any missing/null values.
4. **Visualization** — Use Seaborn/Matplotlib to visualize demand patterns across time, season, weather, etc.
5. **Modeling** — Train and compare multiple regression models:
   - Linear Regression
   - Multiple Regression
   - KNN Regressor
   - Decision Tree Regressor
   - Random Forest Regressor
6. **Evaluation** — Compare models using appropriate metrics (RMSE, RMSLE, R²).
7. **Prediction** — Apply the best model to `test.csv` and generate a submission file.

## 📊 Results

Models were evaluated on a held-out validation set (20% of `train.csv`) using RMSE and R² Score.

| Model | RMSE | R² |
|---|---|---|
| **Random Forest Regressor** | **39.12** | **0.954** |
| Decision Tree Regressor | 58.50 | 0.896 |
| KNN Regressor | 118.29 | 0.576 |
| Linear Regression | 141.25 | 0.396 |

**Best model:** Random Forest Regressor — achieved the lowest error (RMSE ≈ 39) and explained ~95% of the variance in rental counts (R² ≈ 0.954), significantly outperforming the other models.

The strong gap between Random Forest / Decision Tree and Linear Regression / KNN suggests the relationship between features (especially `hour`, `temp`, and `season`) and rental demand is highly non-linear — tree-based ensemble methods capture this much better than linear or distance-based approaches.

## 🛠️ Tech Stack

- Python 3.x
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- Jupyter Notebook

## 📄 License

This project was created for educational purposes as part of a machine learning course assignment.
