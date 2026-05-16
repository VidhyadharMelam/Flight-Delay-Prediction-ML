# Aircraft Maintenance & Delay Pattern Analysis

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.0+-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-1.3+-lightblue.svg)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow.svg)
![Status](https://img.shields.io/badge/Status-In%20Progress-lightgrey.svg)

## 📌 Project Overview

This project analyses real-world airline operational data to identify patterns in flight delays and cancellations, and builds a machine learning classification model to predict the likelihood of a flight delay based on airline, route, and schedule features.

Flight delays cost the global aviation industry billions of dollars annually in operational disruptions, passenger compensation, and resource misallocation. Understanding what drives delays — whether airline-specific, route-specific, or schedule-related — allows airlines and airport operators to take proactive measures to reduce disruption and improve on-time performance.

This project simulates the kind of operational analytics work done at aerospace and aviation technology companies, directly relevant to platforms like **Honeywell Forge Performance+** which helps MRO and airline operations improve efficiency through data-driven decision-making.

---

## 🎯 Problem Statement

Given historical airline operational data including flight routes, schedules, carrier information, and delay records, can we predict whether a flight will be delayed?

- **Input:** Airline, origin, destination, scheduled departure time, day of week, month, carrier code
- **Output:** Delay prediction (Delayed / Not Delayed)
- **Type:** Supervised Binary Classification Problem

---

## 📂 Dataset

**Source:** Bureau of Transportation Statistics (BTS) — Airline Delay and Cancellation Dataset  
**Link:** [Kaggle - Flight Delay and Cancellation Dataset 2019–2023](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023)

This is real US government flight operations data collected by the Bureau of Transportation Statistics, covering millions of domestic flights across all major US carriers.

### Dataset Features

| Feature | Description |
|---|---|
| `YEAR` / `MONTH` / `DAY_OF_WEEK` | Temporal features |
| `OP_CARRIER` | Operating airline carrier code |
| `ORIGIN` / `DEST` | Origin and destination airport codes |
| `CRS_DEP_TIME` | Scheduled departure time |
| `DEP_DELAY` | Departure delay in minutes |
| `ARR_DELAY` | Arrival delay in minutes |
| `CANCELLED` | Whether the flight was cancelled |
| `CARRIER_DELAY` | Delay attributed to the carrier |
| `WEATHER_DELAY` | Delay attributed to weather |
| `NAS_DELAY` | Delay attributed to National Air System |
| `DISTANCE` | Flight distance in miles |

**Target Variable:** Binary classification — flight delayed (DEP_DELAY > 15 minutes = 1) or on time (= 0)

---

## 🏗️ Project Structure

```
aircraft-maintenance-delay-analysis/
│
├── data/
│   └── raw/                        ← Place BTS dataset files here
│
├── notebooks/
│   ├── 01_EDA.ipynb                ← Exploratory Data Analysis
│   ├── 02_preprocessing.ipynb      ← Data Cleaning & Feature Engineering
│   ├── 03_modeling.ipynb           ← Model Training & Comparison
│   └── 04_evaluation.ipynb         ← Evaluation & Results
│
├── src/
│   ├── preprocess.py               ← Data preprocessing functions
│   └── model.py                    ← Model training and evaluation functions
│
├── dashboard/
│   └── delay_dashboard.pbix        ← Power BI Dashboard
│
├── outputs/
│   ├── figures/                    ← Saved plots and visualisations
│   └── models/                     ← Saved trained models
│
├── requirements.txt                ← Python dependencies
└── README.md                       ← Project documentation
```

---

## 🔬 Methodology

### 1. Exploratory Data Analysis (EDA)
- Analysed delay distribution across airlines, routes, and time periods
- Identified top contributing factors to flight delays
- Visualised seasonal and day-of-week delay trends
- Explored cancellation patterns by carrier and route
- Correlation analysis between delay types

### 2. Feature Engineering & Preprocessing
- Created binary target variable: delayed (DEP_DELAY > 15 min) vs on-time
- Extracted time-based features: hour of day, day of week, month, season
- Encoded categorical features: airline carrier, origin, destination airports
- Handled missing values and removed irrelevant columns
- Applied feature scaling where required
- Split data into training and test sets with stratified sampling

### 3. Modelling
Three classification models were built and compared:

| Model | Description |
|---|---|
| Logistic Regression | Baseline classification model |
| Random Forest | Ensemble model capturing complex delay patterns |
| XGBoost | Gradient boosted model for improved classification |

### 4. Evaluation
Models were evaluated using:
- **Accuracy** — overall prediction correctness
- **Precision & Recall** — important given class imbalance in delays
- **F1 Score** — balanced metric for classification
- **Confusion Matrix** — breakdown of prediction errors
- **ROC-AUC Score** — model discrimination ability

---

## 📊 Results

| Model | Accuracy | Precision | Recall | F1 Score | AUC |
|---|---|---|---|---|---|
| Logistic Regression | TBD | TBD | TBD | TBD | TBD |
| Random Forest | TBD | TBD | TBD | TBD | TBD |
| XGBoost | TBD | TBD | TBD | TBD | TBD |

*Results will be updated upon project completion.*

---

## 📈 Power BI Dashboard

The Power BI dashboard visualises:
- Flight delay trends by airline, route, and season
- Cancellation patterns across carriers and airports
- Top delay-contributing factors breakdown
- On-time performance comparison across airlines
- Model prediction summary

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.8+ | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning models and evaluation |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Development environment |

---

## ⚙️ Setup & Installation

### Prerequisites
- Python 3.8 or higher
- Jupyter Notebook or Google Colab
- Power BI Desktop (for dashboard)

### Installation

```bash
# Clone the repository
git clone https://github.com/VidhyadharMelam/aircraft-maintenance-delay-analysis.git

# Navigate to project directory
cd aircraft-maintenance-delay-analysis

# Install required libraries
pip install -r requirements.txt
```

### Dataset Setup
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023)
2. Place the downloaded CSV files inside `data/raw/`
3. Run notebooks in order: 01 → 02 → 03 → 04

### Requirements
```
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
```

---

## 🚀 How to Run

```bash
# Start Jupyter Notebook
jupyter notebook

# Open notebooks in order:
# 1. notebooks/01_EDA.ipynb
# 2. notebooks/02_preprocessing.ipynb
# 3. notebooks/03_modeling.ipynb
# 4. notebooks/04_evaluation.ipynb
```

---

## 🔑 Key Learnings

- Handling large-scale real-world operational datasets
- Understanding class imbalance in classification problems
- Feature engineering from temporal and categorical data
- Comparing classification models and selecting based on business context
- Translating analytical findings into operational insights via dashboards

---

## 🏭 Industry Relevance

This project is directly relevant to real-world airline and aerospace operations:

- **Airlines** use delay prediction to proactively manage crew scheduling and gate assignments
- **Airport operators** use delay pattern analysis to optimise terminal operations
- **Aerospace technology companies** like Honeywell build operational analytics platforms that help MRO facilities reduce turnaround times and improve scheduling efficiency
- **Regulators** like FAA use delay data to monitor carrier performance and identify systemic issues

---

## 📌 Project Status

🔄 **In Progress** — Notebooks and model training currently being developed. Results and dashboard will be updated upon completion.

---

## 👤 Author

**Vidhyadhar Melam**  
[LinkedIn](https://linkedin.com/in/vidhyadhar-melam) | [GitHub](https://github.com/VidhyadharMelam)  
vidhyadhar.melam@outlook.com
