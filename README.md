# Forecast Stability in Commodity Time Series

## Overview
This repository contains the full implementation supporting a postgraduate thesis on **forecast stability in financial time series**, developed using the *Mitsui Commodity Prediction Challenge* dataset.

The study investigates how different modeling choices affect both **predictive accuracy** and **stability over time** in a **non-stationary financial environment**.

The core objective is to compare:
- Feature engineering  
- Adaptive training strategies  
- Model complexity  
- Ensemble methods  

in terms of their impact on:
- predictive performance  
- temporal consistency  
- regime robustness  

---

## Research Focus

The implementation is structured around five research questions:

- **RQ1:** Does feature engineering improve forecast stability?  
- **RQ2:** Are adaptive training methods more effective than feature engineering?  
- **RQ3:** Do complex models outperform simple linear models?  
- **RQ4:** How sensitive are models to market regimes?  
- **RQ5:** Do ensemble methods improve performance and stability?  

---

## Repository Structure
├── faiaz-t1.ipynb # Main experimental notebook
├── results/ # Stored predictions and evaluation outputs
├── data/ # Dataset directory (not included)
└── README.md


---

## Dataset

The experiments use the *Mitsui Commodity Prediction Challenge* dataset:

🔗 **Kaggle Link:**  
➡️ *(https://www.kaggle.com/competitions/mitsui-commodity-prediction-challenge)*

Dataset details:
- 1,961 observations  
- 557 input features  
- 424 target spread series  

Split:
- 1,568 training observations  
- 393 validation observations  

⚠️ Data is not included. Download from Kaggle and set the `DATA_DIR` path in the notebook.

---

## Models Implemented

| Model              | Purpose |
|-------------------|--------|
| Ridge Regression  | Primary baseline and core model |
| LightGBM          | Non-linear benchmark |
| LSTM              | Sequential deep learning model |
| CNN-LSTM          | Hybrid deep learning architecture |

---

## Experimental Design

### Feature Configurations (RQ1)
- Raw features  
- Engineered time-based features  
- Rank-normalized features  

---

### Adaptive Training Strategies (RQ2)
- **Static** — Full training data  
- **Rolling Window**
  - 504 days (accuracy-focused)
  - 1000 days (stability-focused)
- **Time Decay** (λ = 0.001)  
- **Rolling + Decay**

---

### Model Complexity (RQ3)
- Ridge → evaluated on **424 targets**  
- LightGBM, LSTM, CNN-LSTM → evaluated on **30-target subset**

---

### Regime Analysis (RQ4)
- Low-volatility regime  
- High-volatility regime  

---

### Ensemble Models (RQ5)
Evaluated on **50-target subset**:
- Ridge 0.7 / LightGBM 0.3  
- Ridge 0.5 / LightGBM 0.5  
- Ridge 0.3 / LightGBM 0.7  

---

## Evaluation Framework

Models are assessed using both **accuracy** and **stability** metrics:

- **Mean IC** — Predictive accuracy  
- **Rolling IC Standard Deviation** — Temporal stability  
- **Temporal Regime Gap** — Performance drift over time  
- **Volatility Regime Sensitivity** — Robustness across regimes  

---

## Statistical Testing

- Paired *t*-tests across targets  
- Cohen’s *d* for effect size  
- Benjamini–Hochberg correction for multiple testing  
- Significance level: **α = 0.05**

---

## Key Findings

- Adaptive training, especially rolling windows, provides the strongest improvements  
- Ridge Rolling (1000) offers the best balance between accuracy and stability  
- Feature engineering reduces predictive performance  
- Complex models (LightGBM, LSTM, CNN-LSTM) do not outperform Ridge  
- Ensemble models do not improve results and often increase instability  
- All models perform worse in high-volatility regimes  

---

## Requirements

- Python 3.8+  
- numpy  
- pandas  
- scikit-learn  
- lightgbm  
- torch  

Install dependencies:
```bash
pip install numpy pandas scikit-learn lightgbm torch
