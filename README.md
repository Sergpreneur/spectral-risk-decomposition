# Spectral Risk Decomposition in US Equities

This project studies the decomposition of equity risk into **systematic (market / factor-driven)** and **idiosyncratic** components using correlation analysis, rolling dynamics, and **spectral (PCA-based) methods**.

The focus is not on return maximization, but on **understanding risk structure**, factor dominance, and cross-sector interactions in US equity markets.

---

## 📌 Objectives

- Decompose total equity risk into:
  - market-wide (systematic) components  
  - sector-level effects  
  - asset-specific (idiosyncratic) risk
- Study **correlation dynamics** across sectors
- Identify dominant risk factors using **Principal Component Analysis (PCA)**
- Compare factor-based decomposition with **CAPM intuition**
- Build clear, reproducible visualizations commonly used in quantitative research

---

## 📊 Data

- **Source:** Yahoo Finance (via `yfinance`)
- **Frequency:** Daily
- **Assets:**
  - Technology: `AAPL`, `MSFT`, `AVGO`
  - Healthcare: `UNH`, `JNJ`, `AMGN`
  - Consumer Staples: `WMT`, `COST`, `PG`
  - Market proxy: `SPY`
- **Preprocessing:**
  - Adjusted close prices
  - Log / percentage daily returns
  - Missing values removed

---

## 🧠 Methodology

### 1. Systematic Risk Visualization
- Wealth index comparison across sectors
- Long-run relative performance under market exposure

### 2. Correlation Analysis
- Intra-sector correlation matrices
- Cross-sector correlations
- Rolling correlation dynamics (time-varying dependence)

### 3. Spectral Decomposition (PCA)
- PCA applied to standardized return series (correlation-based)
- Scree plots and explained variance ratios
- Interpretation of:
  - PC1 as market factor
  - Higher PCs as sectoral / rotational effects

### 4. Idiosyncratic Risk Estimation
- Reconstruction using first *k* principal components
- Residual variance interpreted as idiosyncratic risk
- Asset-level unexplained variance shares

### 5. CAPM Comparison
- Linear regression against market returns
- Beta interpretation vs PCA-based market exposure

---

## 📈 Visualizations

The notebook includes:
- Wealth index plots
- Correlation heatmaps
- Rolling correlation time series
- PCA scree plots
- Factor loadings
- Idiosyncratic risk bar charts
- Interactive widgets (Play / Slider) for time dynamics

---

## 🛠️ Tech Stack

- Python
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `scikit-learn`
- `yfinance`
- `ipywidgets`

---

## ▶️ How to Run

```bash
pip install yfinance ipywidgets scikit-learn matplotlib seaborn
