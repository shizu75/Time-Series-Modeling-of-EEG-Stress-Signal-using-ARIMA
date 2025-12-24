# Time-Series Modeling of EEG Stress Signal using ARIMA

## Abstract

This repository presents a **classical time-series analysis and forecasting study** applied to an **EEG-based stress signal**, with a focus on **stationarity analysis, ARIMA modeling, and signal decomposition**. The work demonstrates how traditional statistical signal processing techniques can be applied to physiological data, providing interpretability and theoretical grounding alongside modern machine learning approaches.

This study is positioned as a **methodological research artifact**, suitable for **portfolios, signal processing research, and computational neuroscience applications**.

---

## Research Motivation

Electroencephalography (EEG) signals are inherently:
- Noisy
- Non-stationary
- Temporally correlated

Before applying deep learning or advanced models, it is critical to:
- Understand temporal dependencies
- Test stationarity assumptions
- Identify autoregressive and moving-average structures

This project applies **ARIMA (AutoRegressive Integrated Moving Average)** modeling to EEG stress data to:
- Analyze temporal dynamics
- Forecast short-term signal behavior
- Extract interpretable statistical parameters

---

## Dataset Description

- **Source File**: `Stressed.csv`
- **Signal Type**: EEG time-series (stress condition)
- **Samples Used**: 3,200 data points
- **Sampling Context**:
  - Time vector constructed from sampling rate ≈ 128 Hz
  - Total signal duration ≈ 25 seconds

Only a **single EEG channel (row)** is selected for focused time-series modeling.

---

## Preprocessing Steps

1. **Row Selection**
   - A single EEG trace is extracted from the dataset.

2. **Time Axis Construction**
   - Continuous time vector generated using `linspace`.

3. **Type Conversion**
   - Signal converted to NumPy array for numerical processing.

4. **Visualization**
   - Initial segment plotted to inspect raw temporal behavior.

---

## Stationarity Analysis

### Augmented Dickey–Fuller (ADF) Test

The ADF test is used to statistically assess stationarity:

- **Null Hypothesis (H₀)**: Time series is non-stationary
- **Decision Rule**:
  - p-value ≤ 0.05 → Stationary
  - p-value > 0.05 → Non-stationary (differencing required)

The test outcome informs whether differencing is necessary for ARIMA modeling.

---

## Autocorrelation Analysis

### ACF (Autocorrelation Function)
- Identifies correlation between signal and lagged versions
- Guides selection of MA (q) terms

### PACF (Partial Autocorrelation Function)
- Measures direct correlation at specific lags
- Guides selection of AR (p) terms

Both ACF and PACF are plotted for the initial signal segment to support model order selection.

---

## ARIMA Model Selection

### Grid Search Strategy

A systematic grid search is performed over:
- **p** ∈ {0, 1, 2, 3}
- **q** ∈ {0, 1, 2, 3}
- **d** fixed based on stationarity result

### Model Selection Criterion
- **Akaike Information Criterion (AIC)**
- Model with minimum AIC is selected as optimal

---

## Model Fitting

- The optimal ARIMA(p, d, q) model is fitted to the EEG signal
- Model summary includes:
  - AR coefficients
  - MA coefficients
  - Standard errors
  - Log-likelihood
  - AIC and BIC values

These parameters provide **interpretable insight into EEG temporal dynamics**.

---

## Forecasting

- Short-horizon forecasting (10 future steps) is performed
- Forecast values plotted alongside the original signal
- Demonstrates ARIMA’s capability for **local temporal extrapolation**

---

## Seasonal Decomposition

The EEG signal is decomposed into:
- Trend
- Seasonal component
- Residual noise

### Configuration
- **Model**: Additive
- **Period**: 128 samples (aligned with sampling frequency)

This step highlights latent periodicity and noise structure within the EEG signal.

---

## Residual & Parameter Analysis

Extracted elements include:
- Autoregressive parameters (`arparams`)
- Moving average parameters (`maparams`)
- Residual series (`resid`)
- Model selection metrics:
  - AIC
  - BIC

These outputs support **diagnostic evaluation and model validity checks**.

---

## Key Outcomes

- Stationarity formally assessed using ADF
- Temporal dependencies characterized via ACF/PACF
- Optimal ARIMA structure identified via AIC minimization
- Interpretable statistical parameters extracted
- Short-term EEG signal forecasting demonstrated

---

## Research Significance

This project demonstrates:
- Strong grounding in **statistical signal processing**
- Proper methodological workflow for time-series modeling
- Interpretability-first analysis of physiological signals
- A solid baseline preceding deep learning or hybrid approaches

It is particularly relevant for:
- EEG / biosignal analysis
- Stress and affective computing research
- PhD-level work in signal processing or biomedical engineering

---

## Tools & Libraries

- Python 3
- NumPy
- Pandas
- Matplotlib
- Statsmodels

---

## Intended Use

This repository is intended for:
- Academic research
- Methodological demonstrations
- Graduate and PhD portfolios

Not intended for clinical diagnosis or real-time deployment without further validation.

---

## Author Note

This work emphasizes **classical, interpretable modeling of EEG signals**, aligning with rigorous research practices expected in signal processing and computational neuroscience research.
