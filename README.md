# Retail Demand Forecasting & Inventory Decision System

**A data-driven approach to retail demand forecasting, time series analysis, and inventory decision support.**

![Project Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Domain](https://img.shields.io/badge/Domain-Retail%20Analytics-green)

---

## 1. Project Overview

The **Retail Demand Forecasting & Inventory Decision System** is a data analytics and machine learning project designed to forecast future retail demand and support inventory management decisions.

Using historical sales data across multiple stores and products, this project aims to identify sales patterns, analyze trends and seasonality, develop forecasting models, and translate predictions into actionable business insights.

The ultimate goal is to demonstrate how data-driven forecasting can help retail businesses anticipate demand, reduce inventory-related risks, and improve operational decision-making.

## 2. Business Problem

Retail businesses face a continuous challenge: maintaining sufficient product availability while controlling inventory costs.

Two major problems can arise:

- **Stockouts:** insufficient inventory can result in lost sales and customer dissatisfaction.
- **Overstocking:** excessive inventory can increase storage costs, tie up working capital, and create operational inefficiencies.

Without reliable demand forecasts, businesses may struggle to make effective purchasing and inventory planning decisions.

This project investigates how historical sales data can be used to:

- Forecast future product demand.
- Identify increasing and decreasing sales trends.
- Detect recurring seasonal patterns.
- Quantify forecasting uncertainty.
- Identify potential stockout and overstock risks.
- Support inventory planning through data-driven scenarios.

## 3. Project Objectives

The main objectives are to:

1. Acquire and understand historical retail sales data.
2. Assess data quality and prepare the dataset for analysis.
3. Perform exploratory data analysis (EDA).
4. Identify trends, seasonality, and sales variations.
5. Develop baseline forecasting models.
6. Build and compare forecasting approaches.
7. Evaluate model performance using temporal validation.
8. Analyze forecasting errors and prediction uncertainty.
9. Explore probabilistic forecasting using P10, P50, and P90 quantiles.
10. Translate demand forecasts into inventory decision scenarios.
11. Communicate findings through visualizations and business recommendations.

## 4. Project Scope

The initial forecasting framework will focus on daily sales at the product-store level.

The main forecasting variable will be the quantity of products sold (`sales`).

The forecasting horizon will be defined and justified after examining the dataset and evaluating the forecasting requirements.

The project will cover two complementary areas:

**Demand Forecasting**
- Historical sales analysis.
- Time series forecasting.
- Model development and comparison.
- Forecast evaluation and uncertainty analysis.

**Inventory Decision Support**
- Demand-based inventory scenarios.
- Potential stockout and overstock risk analysis.
- Inventory planning recommendations based on explicit assumptions.

The inventory component will be developed according to the availability of relevant stock and operational information.

## 5. Dataset

The proposed dataset is the **Store Item Demand Forecasting Challenge**, available on Kaggle.

Dataset source:

[Store Item Demand Forecasting Challenge — Kaggle](https://www.kaggle.com/competitions/demand-forecasting-kernels-only)

The dataset will be examined to establish:

- Data provenance and access conditions.
- File structure and variable definitions.
- Observation period and data frequency.
- Data quality and completeness.
- Potential limitations for forecasting and inventory analysis.

The dataset characteristics will be documented after direct inspection of the downloaded files.

No experimental findings or model performance figures will be reported without actual verification.

## 6. Methodology

The project will follow a structured analytical workflow.

### 6.1 Data Acquisition and Preparation

- Dataset acquisition.
- Data structure examination.
- Data quality assessment.
- Missing value and duplicate checks.
- Data preprocessing and validation.

### 6.2 Exploratory Data Analysis

- Sales distribution analysis.
- Sales evolution over time.
- Product and store comparisons.
- Trend identification.
- Seasonality analysis.
- Unusual sales variation detection.

### 6.3 Forecasting Model Development

- Baseline forecasting.
- Time series feature engineering.
- Development of forecasting models.
- Model comparison.
- Forecast generation.

### 6.4 Model Evaluation

- Time-based train, validation, and test splitting.
- Rolling-origin backtesting.
- Forecast error analysis.
- Comparison against baseline performance.
- Assessment of model reliability.

### 6.5 Probabilistic Forecasting

Exploration of prediction quantiles:

- P10: lower demand estimate.
- P50: median demand forecast.
- P90: upper demand estimate.

These quantiles will help represent forecasting uncertainty rather than relying exclusively on a single predicted value.

### 6.6 Inventory Decision Support

- Demand-based inventory scenarios.
- Potential stockout risk assessment.
- Overstock risk analysis.
- Scenario-based inventory recommendations.

Recommendations will explicitly account for the limitations of the available data.

## 7. Evaluation Metrics

Forecasting models will be assessed using appropriate error metrics, including:

| Metric | Purpose |
|---|---|
| MAE | Measures average absolute forecasting error. |
| RMSE | Penalizes larger forecasting errors more heavily. |
| WAPE | Measures aggregate absolute error relative to actual demand. |
| MASE | Compares forecasting accuracy against a naive benchmark. |

Metric selection and interpretation will depend on the characteristics of the dataset and the forecasting objective.

All model comparisons will use consistent temporal evaluation procedures.

## 8. Technology Stack

The project will primarily use the following technologies:

| Technology | Purpose |
|---|---|
| Python | Programming and data analysis |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Jupyter Notebook | Interactive analysis and experimentation |
| Git | Version control |
| GitHub | Project documentation and collaboration |

Additional technologies may be introduced when justified by specific technical requirements.

## 9. Repository Structure

The repository will progressively adopt the following organization:

```text
sales-forecasting/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   └── 04_demand_forecasting.ipynb
│
├── src/
│   ├── data/
│   ├── features/
│   ├── models/
│   └── evaluation/
│
├── reports/
│
├── dashboard/
│
├── tests/
│
├── README.md
├── requirements.txt
└── .gitignore
```

The structure will evolve as the project develops.

## 10. Results and Findings

This section will be updated as experiments are completed.

It will include:

- Exploratory analysis findings.
- Forecasting model comparisons.
- Model performance metrics.
- Forecast visualizations.
- Error analysis.
- Business implications.

Only verified experimental results will be presented.

## 11. Business Recommendations

The final objective is to translate forecasting outputs into useful business insights.

Potential recommendations will address:

- Products with increasing or decreasing demand.
- Potential inventory shortages.
- Potential excess inventory.
- Demand uncertainty.
- Inventory planning scenarios.

Recommendations will be supported by analytical findings and clearly documented assumptions.

## 12. Limitations

The reliability and scope of the inventory recommendations will depend on the information available in the selected dataset.

In particular, the proposed dataset may not provide:

- Actual inventory levels.
- Product purchasing costs.
- Selling prices.
- Procurement lead times.
- Storage costs.
- Promotional information.

Consequently, demand forecasting and inventory optimization will be treated as distinct analytical problems.

Where operational information is unavailable, inventory recommendations will be presented as illustrative scenarios rather than validated optimal purchasing decisions.

## 13. Project Status and Roadmap

**Current status: In Progress**

| Phase | Description | Status |
|---|---|---|
| 1 | Project definition and business understanding | In Progress |
| 2 | Dataset acquisition and exploration | Planned |
| 3 | Data cleaning and preparation | Planned |
| 4 | Exploratory data analysis | Planned |
| 5 | Baseline forecasting | Planned |
| 6 | Forecasting model development | Planned |
| 7 | Backtesting and model evaluation | Planned |
| 8 | Probabilistic forecasting | Planned |
| 9 | Inventory decision support | Planned |
| 10 | Visualization and dashboard development | Planned |
| 11 | Documentation and final presentation | Planned |

## 14. Author

**Katy Malimeta**

GitHub: [katymalimenta-code](https://github.com/katymalimenta-code)

**Project:** Retail Demand Forecasting & Inventory Decision System

*Developed as part of a professional portfolio in Data Analytics and Data Science applied to business decision-making.*

---

**Project Philosophy:** Build, analyze, evaluate, explain, and improve.

The priority is to develop a reproducible and methodologically sound forecasting system whose results can be understood, interpreted, and defended in a professional environment.
