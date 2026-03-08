# InflationScope

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://inflationdashboard.streamlit.app)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.25+-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Prophet](https://img.shields.io/badge/Prophet-forecasting-blue)](https://facebook.github.io/prophet/)
[![Plotly](https://img.shields.io/badge/Plotly-interactive-3F4F75?logo=plotly&logoColor=white)](https://plotly.com/)
[![FRED API](https://img.shields.io/badge/FRED_API-data-red)](https://fred.stlouisfed.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Version](https://img.shields.io/badge/version-v1.0-blue.svg)

> **Interactive inflation forecasting dashboard with policy simulation — built with Python, Prophet, SARIMA, Streamlit, and the FRED API**

---

## 🚀 Live Demo

**[→ Launch the Dashboard](https://inflationdashboard.streamlit.app/)**

---

## Why I Built This

As a data science student fascinated by both macroeconomics and machine learning, I wanted a project that goes beyond toy datasets. InflationScope ingests 19 real Federal Reserve time series, engineers 112+ features, trains three forecasting models, and lets you simulate policy shocks in real time — all in a polished, interactive web app.

Questions it helps answer:
- *What happens to inflation if the Fed raises rates by 2%?*
- *How much does a spike in M2 money supply affect prices 12 months out?*
- *Which model — SARIMA, Prophet, or their ensemble — has the lowest RMSE on recent data?*

---

## ⚡ Project Stats

| Metric | Value |
|---|---|
| Historical data | **306 months** (Jan 1995 – Dec 2025) |
| FRED data series | **19 macroeconomic indicators** |
| Engineered features | **112+** YoY/MoM/real-value transforms |
| Forecast models | **3** (SARIMA, Prophet, Ensemble) |
| Forecast horizon | **12 months** with confidence intervals |
| Policy lag structure | **3, 6, 12-month** beta-calibrated lags |

---

## 🗺️ Architecture & Data Flow

```mermaid
flowchart LR
    A[FRED API\n19 Series] -->|ETag-cached\nHTTP fetcher| B[Data Ingestion\ndata_ingest.py]
    B -->|Raw CSVs| C[Feature Engineering\nfeatures.py\n112+ features]
    C --> D{Modeling\nmodeling.py}
    D --> D1[SARIMA]
    D --> D2[Prophet]
    D --> D3[Ensemble]
    D1 & D2 & D3 -->|12-month forecasts\n+ confidence intervals| E[Policy Simulator\nsimulator.py]
    E -->|Lagged beta\ncoefficients| F[Streamlit Dashboard\napp/app.py]
    F --> G[Interactive Charts\nPlotly]
    F --> H[Policy Sliders\n& Scenarios]
```

**Pipeline summary:**
1. `data_ingest.py` — `FREDDataFetcher` pulls 19 series with ETag caching & retry/rate-limit strategy
2. `features.py` — `FeatureEngineer` computes YoY %, MoM %, real values, z-scores
3. `modeling.py` — Abstract `BaseModel` with SARIMA, Prophet, Ensemble subclasses; empirical confidence intervals
4. `simulator.py` — `PolicySimulator` applies Fed funds / M2 / fiscal shocks using 3/6/12-month lag coefficients calibrated from historical data
5. `app/app.py` — Streamlit frontend with custom CSS, Plotly charts, and interactive policy controls

---

## ✨ Key Features

### 📊 Interactive Policy Playground
- Sliders for Fed funds rate, M2 money supply, and fiscal spending
- Instant simulation of policy shocks with lagged effect modelling
- Pre-built historical scenario playback (COVID-19, 2008 GFC, 1970s stagflation)

### 🔮 Forecasting Engine
- Three models: **SARIMA**, **Prophet**, **Ensemble Average**
- 12-month forward forecasts with empirical confidence intervals
- Model comparison view showing individual vs. ensemble performance

### 📚 Educational Layer
- Inline explanations for every economic indicator
- Historical context tied to real market events
- Designed to be accessible without a formal economics background

---

## 🗂️ Repository Structure

```
InflationScope/
├── app/
│   ├── app.py                          # Main Streamlit dashboard (~45 KB)
│   └── test_app.py                     # App-level smoke tests
├── src/
│   ├── __init__.py
│   ├── config.py                       # Constants, FRED series definitions, model params
│   ├── data_ingest.py                  # FREDDataFetcher: ETag caching, retry, rate-limit
│   ├── features.py                     # FeatureEngineer: 112+ YoY/MoM/real-value features
│   ├── modeling.py                     # BaseModel ABC → SARIMA, Prophet, Ensemble
│   ├── simulator.py                    # PolicySimulator: lagged beta-coefficient shocks
│   ├── utils.py                        # YoY, MoM, z-score helper functions
│   ├── dashboard.py                    # Dashboard helper utilities
│   └── data_fetcher.py                 # Low-level data fetch helpers
├── data/
│   ├── forecasts/                      # Serialised model files (.pkl) and forecast CSVs
│   ├── processed/                      # beta_coefficients.json, feature_table.csv
│   └── raw/                            # 19 raw FRED series CSVs (1995–2025)
├── notebooks/
│   ├── 01_eda.ipynb                    # Exploratory data analysis
│   ├── 02_model_selection.ipynb        # Model benchmarking
│   └── 03_beta_calibration.ipynb       # Policy shock calibration
├── tests/
│   ├── __init__.py
│   └── test_data_ingest.py             # Unit tests with mocked FRED API responses
├── .env.example                        # Environment variable template
├── .pre-commit-config.yaml             # Pre-commit hooks (black, flake8, isort)
├── requirements.txt                    # Python dependencies
└── project_structure.txt               # Full annotated file tree
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.11+ |
| Web framework | Streamlit ≥ 1.25 |
| Time-series models | Prophet ≥ 1.1, Statsmodels (SARIMA) |
| Feature engineering | Pandas ≥ 1.5, NumPy ≥ 1.21, scikit-learn ≥ 1.0 |
| Visualisation | Plotly ≥ 5.15, Matplotlib ≥ 3.5 |
| Data source | FRED API (Federal Reserve Bank of St. Louis) |
| HTTP | Requests ≥ 2.28 (ETag caching, retry strategy) |
| Config | python-dotenv ≥ 0.19 |
| Code quality | pre-commit, black, flake8, isort |
| Deployment | Streamlit Cloud (CI via GitHub) |

---

## 📦 Prerequisites & Local Setup

### Prerequisites
- Python 3.11+
- A free **FRED API key** from [fred.stlouisfed.org/docs/api/api_key.html](https://fred.stlouisfed.org/docs/api/api_key.html)

### Quick Start (live version)
**[https://inflationdashboard.streamlit.app/](https://inflationdashboard.streamlit.app/)**

### Local Installation

```bash
git clone https://github.com/dhrxv8/InflationScope.git
cd InflationScope
pip install -r requirements.txt
```

### Configuration

```bash
cp .env.example .env
# Open .env and add your FRED API key:
# FRED_API_KEY=your_api_key_here
```

### Run the Dashboard

```bash
streamlit run app/app.py
```

---

## 📡 FRED Data Series (19 Indicators)

| Category | Series | FRED ID |
|---|---|---|
| Consumer Prices | CPI, Core CPI | CPIAUCSL, CPILFESL |
| PCE | PCE, Core PCE | PCEPI, PCEPILFE |
| Producer Prices | PPI, PPI Core | PPIACO, PPIFCG |
| Money Supply | M1, M2 | M1SL, M2SL |
| Interest Rates | Fed Funds, 10Y Treasury, 2Y Treasury | FEDFUNDS, DGS10, DGS2 |
| Employment | Unemployment Rate, Nonfarm Payrolls | UNRATE, PAYEMS |
| Other | GDP, Industrial Production, Oil Price, Housing Starts, Mortgage Rate, USD Index | GDP, INDPRO, DCOILWTICO, HOUST, MORTGAGE30US, DTWEXBGS |

---

## 🧠 What I Learned

| Skill | Accomplishment |
|---|---|
| **Time-series modelling** | Implemented and benchmarked SARIMA, Prophet, and a custom ensemble; achieved improved forecast accuracy through model averaging |
| **Feature engineering** | Built 112+ features (YoY %, MoM %, real values, z-scores) from 19 raw macro series using a reusable `FeatureEngineer` class |
| **Policy simulation** | Designed a `PolicySimulator` with empirically calibrated 3/6/12-month lag structures matching real monetary transmission delays |
| **API & caching** | Implemented ETag-based HTTP caching and retry logic to handle FRED API rate limits without stale data |
| **Full-stack DS** | Took a project from raw FRED data → EDA notebooks → production Streamlit app with custom CSS and Plotly charts |
| **Software engineering** | Applied abstract base classes, pre-commit hooks, mocked unit tests, and environment-based config management |

---

## 📬 Contact

- **GitHub**: [@dhrxv8](https://github.com/dhrxv8)
- **LinkedIn**: [linkedin.com/in/dhruvrao29](https://www.linkedin.com/in/dhruvrao29/)
- **Email**: drao18@asu.edu
