# 📊 Hierarchical Time-Series Forecasting & Reconciliation

Author: Valentin Mitrofanov  
Project type: Jupyter Notebook (Data Science / Forecasting)

---

## 🔎 Overview
This project demonstrates **hierarchical forecasting with reconciliation**, a critical approach in time series analysis where forecasts must remain **coherent across multiple aggregation levels** (e.g., products → categories → total).  

If series are forecasted independently, their sums often don’t align (e.g., product-level forecasts don’t equal the category total). Reconciliation fixes this issue by enforcing **structural consistency**.

We implement and compare three well-known reconciliation methods:
- **Bottom-Up (BU)**  
- **Top-Down (TD)**  
- **MinT (Minimum Trace)** with OLS, Diagonal, and Shrinkage variants  

The project includes:
- **Synthetic weekly sales dataset (2021–2023)**  
- **Holiday calendar (synthetic exogenous regressor)**  
- **Bonus real dataset (H2O monthly time series)**  

Deliverables include **fully documented code, metrics, visualizations, and exports**.

---

## 📂 Repository Structure
```
.
├── data
│   ├── h2o.csv                  # Real-world dataset (H2O monthly time series)
│   ├── holiday_calendar.csv     # Synthetic holiday flag dataset
│   └── hts_sales_weekly.csv     # Synthetic weekly sales dataset
├── final
│   ├── exports
│   │   ├── metrics_cv_summary.csv   # Metrics from rolling-origin backtest
│   │   ├── metrics_holdout.csv      # Metrics from hold-out evaluation
│   │   └── reconciled_forecasts.csv # Final reconciled forecasts
│   └── Hierarchical_Forecasting_Reconciliation_FINAL.ipynb  # Main notebook
├── README.md                   # Documentation and setup instructions
└── requirements.txt            # Python dependencies
```

---

## ⚙️ Setup Instructions

### 1. Clone or Download
Make sure you have the repository locally:
```bash
git clone https://github.com/valentinsw/hts-forecast-reconciliation.git
cd hts-forecast-reconciliation
```

### 2. Create Virtual Environment
It is **highly recommended** to use a dedicated virtual environment:
```bash
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows (PowerShell)
```

### 3. Install Dependencies
All required packages are listed in `requirements.txt`. Install them with:
```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter
Start Jupyter Lab or Notebook inside the environment:
```bash
jupyter lab
```
or
```bash
jupyter notebook
```

---

## ▶️ Running the Project
1. Open **`final/Hierarchical_Forecasting_Reconciliation_FINAL.ipynb`**.  
2. Run all cells sequentially (`Kernel > Restart & Run All`).  
3. Outputs will include:
   - Data preparation and validation
   - Seasonal decomposition
   - Model fitting and reconciliation (BU, TD, MinT)
   - Evaluation metrics (RMSE, sMAPE, MASE)
   - Visualizations (forecasts, residuals, heatmaps, prediction intervals)
   - Bonus analysis with **H2O real dataset**
4. Exports are automatically written into `final/exports/`:
   - `reconciled_forecasts.csv` → reconciled forecast values (long format)  
   - `metrics_holdout.csv` → evaluation metrics for hold-out horizon  
   - `metrics_cv_summary.csv` → evaluation metrics from cross-validation  

---

## ✅ Why Every File Matters
- **`data/`** → Essential input datasets (without them the notebook cannot run).  
- **`final/Hierarchical_Forecasting_Reconciliation_FINAL.ipynb`** → Main project deliverable.  
- **`final/exports/`** → Ready-to-use outputs for further analysis or reporting.  
- **`requirements.txt`** → Ensures reproducibility across environments.  
- **`README.md`** → Documentation for setup and execution.  

This guarantees the project is **fully reproducible** by anyone.

---

## 📚 References
- Wickramasuriya, S. L., Athanasopoulos, G., & Hyndman, R. J. (2019). *Optimal Forecast Reconciliation for Hierarchical and Grouped Time Series through Trace Minimization*.  
- Hyndman, R. J. & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice (3rd ed.)*.  
- Ledoit, O., & Wolf, M. (2004). *A Well-Conditioned Estimator for Large-Dimensional Covariance Matrices*.  
- [Statsmodels documentation](https://www.statsmodels.org/)  
- [scikit-learn LedoitWolf](https://scikit-learn.org/stable/modules/generated/sklearn.covariance.LedoitWolf.html)  
- [skforecast datasets](https://github.com/skforecast/skforecast-datasets)

---

## 🏁 Closing Note
This notebook is designed as both a **technical demonstration** and a **learning resource**.  
It can be **extended to real-world data** (e.g., retail, energy, tourism, water quality) while retaining the same reconciliation framework.
