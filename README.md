# 🏈 NFL Game Outcome Predictor

A machine learning project that predicts NFL game outcomes using historical game data, betting odds, and play-by-play statistics — built with Neural Network and Random Forest models.

---

## 📌 About the Project

This project uses over 10 years of NFL game data (2009–2020) to predict game outcomes such as total points scored and win margins. The data was sourced from NFL betting odds and play-by-play statistics, cleaned and combined into a unified dataset, and then used to train and compare two machine learning models.

---

## 🗂️ Project Structure

```
CSC_219/
├── data/
│   └── nfl_odds_data/        # Raw NFL betting odds (2009–2020, Excel files)
├── data_processing/
│   ├── odds_data_processing.py        # Cleans and processes betting odds data
│   ├── play_by_play_data_processing.py # Processes play-by-play game data
│   └── nfl_combine_data_processing.py  # Merges odds + play-by-play into one dataset
├── nfl_combined_data/         # Final merged dataset (per season)
├── processed_nfl_odds_data/   # Cleaned odds CSVs (per season)
├── processed_nfl_play_by_play_data/ # Cleaned play-by-play CSVs
└── models/
    ├── Neural Network Model.ipynb   # ANN model training and evaluation
    └── Random Forest Model.ipynb    # Random Forest model + data exploration
```

---

## ✨ What the Project Does

**Data Processing:**
- Cleans and standardizes 11 seasons of NFL betting odds data
- Processes play-by-play data extracting features like touchdowns, sacks, penalties, interceptions, fumbles, field goals and more
- Merges both datasets into a combined dataset of **2,107 games with 29 features**

**Models:**
- **Neural Network (ANN)** — 2 hidden layers (10 and 7 neurons), ReLU activation, trained with Adam optimizer over 100 epochs
- **Random Forest** — Includes full exploratory data analysis (EDA) with visualizations

**Target Variable:** Total points scored per game (regression)

---

## 🛠️ Technologies Used

- Python
- Pandas, NumPy
- Scikit-learn (OneHotEncoder, MinMaxScaler, Pipeline, train_test_split)
- TensorFlow / Keras
- Matplotlib, Seaborn
- Jupyter Notebook

---

## 🚀 How to Run

### Prerequisites
- Python 3.x
- Jupyter Notebook
- Install dependencies:
```bash
pip install pandas numpy scikit-learn tensorflow matplotlib seaborn openpyxl
```

### Steps
1. Clone or download this repository
2. Run the data processing scripts first (optional — processed data is already included):
```bash
cd data_processing
python odds_data_processing.py
python play_by_play_data_processing.py
python nfl_combine_data_processing.py
```
3. Open and run the model notebooks:
```bash
cd models
jupyter notebook
```
4. Open **Random Forest Model.ipynb** for EDA and Random Forest results
5. Open **Neural Network Model.ipynb** for the ANN model

---

## 👥 Authors

- **Sanjana Shah** — [@shahsanju](https://github.com/shahsanju)
