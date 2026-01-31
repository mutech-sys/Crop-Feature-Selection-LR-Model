# Crop-Feature-Selection-LR-Model

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Machine Learning](https://img.shields.io/badge/ML-Supervised%20Learning-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)


## 🎯 Problem Statement

Farmers face critical decisions each planting season: **Which crop will thrive best in their soil?**

Measuring soil metrics can be expensive and time-consuming. This project aims to:
- Identify which soil measurement is **most important** for crop selection

---

## 📊 Dataset

The project uses the `soil_measures.csv` dataset containing **2,200 soil samples** with the following features:

| Feature | Description | Type |
|---------|-------------|------|
| **N** | Nitrogen content ratio in soil | Continuous |
| **P** | Phosphorous content ratio in soil | Continuous |
| **K** | Potassium content ratio in soil | Continuous |
| **pH** | pH value of soil (acidity/alkalinity) | Continuous |
| **crop** | Optimal crop for given soil condition | Categorical (Target) |

### Crop Categories (22 total):
Rice, Maize, Chickpea, Kidneybeans, Pigeonpeas, Mothbeans, Mungbean, Blackgram, Lentil, Pomegranate, Banana, Mango, Grapes, Watermelon, Muskmelon, Apple, Orange, Papaya, Coconut, Cotton, Jute, Coffee

---

## 🔬 Methodology

### 1. **Data Preparation**
- Load soil measurement data
- Split features (N, P, K, pH) from target variable (crop)
- Divide data into training (80%) and testing (20%) sets with stratification

### 2. **Feature Importance Analysis**
- Train separate Logistic Regression models for each soil feature
- Evaluate each feature independently using F1-score
- Identify the single most predictive feature

### 3. **Model Evaluation**
- Use weighted F1-score to handle multi-class classification
- Compare performance across all four features

---

## 🏆 Key Findings

### Feature Performance Results:

| Feature | F1-Score | Predictive Power |
|---------|----------|------------------|
| **K (Potassium)** | **0.283** | ⭐ **BEST** |
| P (Phosphorous) | 0.147 | Good |
| N (Nitrogen) | 0.095 | Moderate |
| pH | 0.075 | Low |

**Conclusion:** **Potassium (K)** is the most important soil feature for predicting optimal crop selection, achieving nearly **2x better performance** than Phosphorous and **4x better** than pH.

---

## 🛠️ Technologies Used

- **Python 3.11**
- **pandas** - Data manipulation and analysis
- **scikit-learn** - Machine learning algorithms and evaluation metrics
  - `LogisticRegression` - Multi-class classification model
  - `train_test_split` - Data splitting
  - `metrics` - Model evaluation (F1-score)

---

## 📁 Project Structure

```
CropWise/
│
├── notebook.ipynb          # Jupyter notebook with full analysis
├── soil_measures.csv       # Dataset with soil measurements
├── requirements.txt        # Python dependencies
└── README.md              # Project documentation (this file)
```

---

## 🚀 Getting Started

### Prerequisites
- Python 3.11
- pip (Python package manager)

### Installation

1. **Clone or download this repository**
   ```bash
   cd Crop-Feature-Selection-LR-Model
   ```

2. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run all cells** to see the analysis and results

---

## 🧪 Model Details

### Algorithm: Logistic Regression
- **Type:** Multi-class classification
- **Configuration:** Multinomial (handles 22 crop categories)
- **Training approach:** Individual feature evaluation

### Evaluation Metric: F1-Score
- **Range:** 0.0 (worst) to 1.0 (perfect)
- **Type:** Weighted average across all crop classes
- **Purpose:** Balances precision and recall for imbalanced datasets

### Data Split Strategy
- **Training:** 80% (1,760 samples)
- **Testing:** 20% (440 samples)
- **Method:** Stratified split (maintains crop proportions)
- **Random state:** 42 (ensures reproducibility)

---
