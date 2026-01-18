# KPI Sentinel

A production-style retail KPI anomaly detection and hierarchical root cause analysis system built on the M5 Forecasting (Walmart daily sales) dataset.

## Project Overview

KPI Sentinel is an end-to-end decision support analytics product that:

1. Computes business KPIs (units, revenue, avg_price, price_index, zero_sales_rate, demand_volatility) at daily granularity
2. Detects anomalies using seasonality-aware baselines (STL decomposition with weekly seasonality)
3. Attributes root cause using hierarchical contribution analysis (global -> state -> store -> department)
4. Provides a Streamlit dashboard and auto-generated incident reports

This is not just a model, but a complete analytics system designed for retail operations teams.

## Dataset Description

The system uses the **M5 Forecasting Competition** dataset from Walmart, which includes:

| File | Description |
|------|-------------|
| `sales_train_evaluation.csv` | Daily unit sales for 30,490 products across 10 stores over ~1,900 days |
| `calendar.csv` | Date information including events (holidays, sporting events) and SNAP benefit days |
| `sell_prices.csv` | Weekly selling prices by store and item |

### Data Hierarchy

```
Global
  |-- State (CA, TX, WI)
        |-- Store (CA_1, CA_2, CA_3, CA_4, TX_1, TX_2, TX_3, WI_1, WI_2, WI_3)
              |-- Department (FOODS_1, FOODS_2, FOODS_3, HOBBIES_1, HOBBIES_2, HOUSEHOLD_1, HOUSEHOLD_2)
                    |-- Item (30,490 unique products)
```

## KPI Definitions

All KPIs are computed daily at multiple hierarchy levels:

| KPI | Definition | Business Meaning |
|-----|------------|------------------|
| `units` | sum(daily units sold) | Sales volume |
| `revenue` | sum(units * sell_price) | Sales value |
| `avg_price` | revenue / units | Revenue-weighted average price |
| `price_index` | avg_price / rolling_median(avg_price, 28d) | Price relative to recent history |
| `zero_sales_rate` | count(series with 0 sales) / total series | Stockout indicator |
| `demand_volatility` | rolling MAD of units (28d) | Demand stability measure |

## Methodology

### Baseline Computation

The system uses **STL (Seasonal-Trend decomposition using Loess)** with:
- Period = 7 (weekly seasonality)
- Robust fitting to handle outliers
- Baseline = Trend + Seasonal components

### Anomaly Scoring

Robust scoring using **Median Absolute Deviation (MAD)**:

```
sigma(t) = rolling_MAD(residual, 28 days)
score(t) = residual(t) / sigma(t)
anomaly_flag = |score| >= 3.5
```

### Severity Calculation

Two severity measures are computed:
- **Z-severity**: min(100, 20 * |score|)
- **Pct-severity**: min(100, 100 * |pct_change|)

### False Positive Controls

1. **Cooldown**: After a flagged anomaly, suppress next 2 days unless severity increases by >25%
2. **Event Grouping**: Consecutive anomaly days form a single incident event

### Root Cause Analysis

Hierarchical contribution analysis at the anomaly peak date:

1. Identify child segments in the hierarchy
2. Compute before/after metrics (28-day window vs peak day)
3. Calculate share changes and value deltas
4. Rank drivers by: `0.7 * |delta_value| + 0.3 * |delta_share| * |total_after|`

## Evaluation Approach

Since M5 has no anomaly labels, evaluation uses **synthetic anomaly injection**:

1. Select representative series across metrics and levels
2. Inject known anomalies (e.g., 30% revenue drop, 20% price spike)
3. Run detection and compute:
   - Event-level Precision, Recall, F1
   - Mean Time to Detect (MTTD)
   - False Positives per 30 days

See `notebooks/02_detection_eval.ipynb` for detailed evaluation.

## Repository Structure

```
kpi-sentinel/
|-- README.md                 # This file
|-- requirements.txt          # Python dependencies
|-- .gitignore               # Git ignore rules
|
|-- data/
|   |-- raw/                 # Place M5 dataset files here
|   |   |-- sales_train_evaluation.csv
|   |   |-- calendar.csv
|   |   |-- sell_prices.csv
|   |
|   |-- processed/           # Generated artifacts
|       |-- item_daily.parquet
|       |-- metric_facts.parquet
|       |-- anomalies.parquet
|       |-- rca_drivers.parquet
|       |-- ground_truth_events.parquet
|
|-- src/
|   |-- config.py            # Global constants and parameters
|   |-- utils.py             # Utility functions
|   |-- m5_ingest.py         # Data ingestion pipeline
|   |-- kpi_build.py         # KPI computation
|   |-- baseline.py          # STL baseline model
|   |-- detect.py            # Anomaly detection
|   |-- root_cause.py        # Hierarchical RCA
|   |-- report.py            # Incident report generation
|
|-- app/
|   |-- streamlit_app.py     # Dashboard application
|
|-- notebooks/
|   |-- 01_data_prep_eda.ipynb      # Data exploration
|   |-- 02_detection_eval.ipynb     # Detection evaluation
|   |-- 03_rca_examples.ipynb       # RCA examples
|
|-- outputs/
|   |-- reports/             # Generated incident reports
|   |-- figures/             # Generated plots
|
|-- tests/
    |-- test_detect.py       # Detection unit tests
    |-- test_root_cause.py   # RCA unit tests
```

## How to Run

### Prerequisites

- Python 3.11+
- M5 dataset files in `data/raw/`

### Installation

```bash
# Clone or download the project
cd kpi-sentinel

# Install dependencies
pip install -r requirements.txt
```

### Data Pipeline

Run the pipeline in sequence:

```bash
# Step 1: Ingest and transform M5 data
python -m src.m5_ingest

# Step 2: Compute KPIs at all hierarchy levels
python -m src.kpi_build

# Step 3: Detect anomalies
python -m src.detect

# Step 4: Run root cause analysis
python -m src.root_cause
```

### Dashboard

Launch the Streamlit dashboard:

```bash
streamlit run app/streamlit_app.py
```

The dashboard provides three pages:
1. **Overview**: KPI trends with anomaly markers
2. **Root Cause Explorer**: Drill down into anomaly drivers
3. **Incident Report Generator**: Generate downloadable reports

### Running Tests

```bash
pytest tests/ -v
```

## Configuration

Key parameters in `src/config.py`:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `STL_PERIOD` | 7 | Weekly seasonality period |
| `MAD_WINDOW` | 28 | Rolling window for MAD calculation |
| `ANOMALY_Z` | 3.5 | Z-score threshold for anomaly flagging |
| `COOLDOWN_DAYS` | 2 | Days to suppress after flagged anomaly |
| `BEFORE_WINDOW_DAYS` | 28 | Days before peak for RCA comparison |
| `MIN_HISTORY_DAYS` | 35 | Minimum history before scoring |

## Incident Reports

Reports are generated in Markdown format and include:

1. **Summary**: What happened (metric, segment, direction, magnitude)
2. **KPI Trend**: Observed vs expected values
3. **Severity Assessment**: Z-severity and percentage severity scores
4. **Top Drivers**: Hierarchical breakdown of contributing segments
5. **Calendar Context**: Events, SNAP status, weekday information
6. **Recommended Checks**: Rule-based investigation suggestions

Example recommendations:
- Revenue drop + stable avg_price -> Investigate demand/supply disruption
- avg_price spike -> Inspect sell_price changes by store/item
- zero_sales_rate spike -> Check for stockouts in top affected segments

## Technical Notes

### Memory Management

The M5 dataset is large (~30M records when melted). The ingestion pipeline uses:
- Chunked processing for the sales file
- Selective column loading where possible
- Parquet format for efficient storage and retrieval

### Performance

- KPI computation uses vectorized pandas operations
- STL decomposition is applied per-series (parallelization possible)
- RCA queries are indexed by event_id for fast lookup

## License

This project is provided for educational and demonstration purposes.

## Acknowledgments

- M5 Forecasting Competition organizers and Walmart for the dataset
- statsmodels library for STL implementation
- Streamlit for the dashboard framework
