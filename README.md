# Flood Risk Prediction for Kulon Progo Regency Based on Weather and Topography Data Using the LSTM Method

Undergraduate Thesis — Bachelor's Degree Program in Informatics, Faculty of Industrial Technology, Universitas Ahmad Dahlan.

**Author:** Faris Nur Rizqiawan (Student ID: 2200018084)

## Description

This research builds a flood risk prediction model for Kulon Progo Regency using a **Dual-Input Deep Stacked LSTM** architecture optimized with an **Enhanced Bahdanau Attention** mechanism. The model processes a fusion of temporal (weather) and spatial (topography) data spanning 20 years (2006–2025) to predict rainfall for horizons H+1 through H+7, which is then used to compute a flood risk score and classification for 85 villages.

Data sources:
- Historical weather data (rainfall, air temperature, relative humidity, solar radiation) extracted from **Google Earth Engine (GEE)**.
- Topography data (elevation, slope, distance to river, land use) from Indonesia's **Geospatial Information Agency (BIG)**, processed with **QGIS** and **GeoPandas**.

The model is evaluated using MAE, MSE, RMSE, and MAPE metrics, across four architecture scenarios tested progressively (plain LSTM → LSTM + Attention → Stacked LSTM + Attention → Deep Stacked LSTM + Enhanced Attention).

## Key Results

The best-performing model (Scenario 4 — Deep Stacked LSTM + Enhanced Bahdanau Attention) achieved:

| Metric | Value |
|---|---|
| MAE | 1.0077 mm/day |
| MSE | 4.3332 |
| RMSE | 2.0816 mm/day |
| MAPE | 11.73% |

Flood risk classification across 85 villages:
- **Moderate**: 62.4% (53 villages)
- **Low**: 15.3% (13 villages)
- **High**: 21.2% (18 villages)
- **Very High**: 1.2% (1 village — Demen)

## Research Pipeline

1. **Data extraction** — Weather data via GEE (CHIRPS, ERA5-Land) and topography data via BIG/QGIS/ESA WorldCover.
2. **Preprocessing** — Missing value cleaning, data type handling, date parsing, outlier/negative value handling.
3. **Data fusion** — Merging weather and topography datasets by village key.
4. **Feature engineering** — Time extraction, cyclical encoding, log1p transformation, lag & rolling mean features, normalization (MinMaxScaler).
5. **Sequence building** — Sliding window for time series data, chronological train/validation/test split.
6. **Modeling** — Four LSTM architecture scenarios trained with Huber Loss and the Adam optimizer, using EarlyStopping, ModelCheckpoint, and ReduceLROnPlateau callbacks.
7. **Evaluation** — MAE/MSE/RMSE/MAPE computed per horizon (H+1–H+7).
8. **Risk scoring & classification** — A per-village flood risk score is computed from a combination of topography parameters and rainfall predictions, then classified into risk categories.

## Tech Stack

- **Programming language**: Python
- **Deep learning**: TensorFlow / Keras (LSTM, custom Bahdanau Attention layer)
- **Data processing**: Pandas, NumPy
- **Geospatial**: GeoPandas, Google Earth Engine API (GEE), QGIS (external tool, not installed via pip)
- **Machine learning utilities**: Scikit-Learn (MinMaxScaler, LabelEncoder), Joblib (saving scalers/encoders)
- **Visualization**: Matplotlib, Seaborn
- **Experiment environment**: Kaggle Notebook (Tesla P100-PCIE-16GB GPU) & Google Colab
- **Supporting tools**: Visual Studio Code, Windows 11

## Installation

```bash
# Clone the repository
git clone <repo-url>
cd <repo-name>

# (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

> Note: Using the Google Earth Engine API (`earthengine-api`) requires authenticating your GEE account first by running `earthengine authenticate` or `ee.Authenticate()` in a notebook.
>
> QGIS is used as an external application (not a Python library) for part of the spatial data processing (elevation & slope), so it needs to be installed separately from https://qgis.org if you want to reproduce that step.

## Project Structure (suggested)

```
├── data/                  # Weather & topography datasets (raw and preprocessed)
├── notebooks/             # Jupyter/Colab/Kaggle notebooks for each pipeline stage
├── models/                # Saved models (.h5) along with scalers/encoders (.pkl)
├── src/                   # Python scripts (preprocessing, model, evaluation)
├── requirements.txt
└── README.md
```

Adjust the structure above to match the actual folder layout in your repository.

## Hardware & Software Specifications

**Hardware:**
- Processor 2.6 GHz
- RAM 8 GB
- SSD 512 GB
- Cloud GPU: Tesla P100-PCIE-16GB (Kaggle)

**Software:**
- Windows 11
- Visual Studio Code
- Kaggle Notebook & Google Colab
- Python
- GEE Code Editor
- QGIS

## Keywords

Flood Risk Prediction; Data Fusion; Kulon Progo; LSTM Attention; Topography

## License

This document is the result of an undergraduate thesis for academic purposes at Universitas Ahmad Dahlan. Adjust this license section as needed for repository publication (e.g. MIT, or a note that the code/writing is for academic purposes only).
