# Los Angeles Restaurant Market Feasibility Analysis

## Overview
Academic data analytics project completed as part of TripleTen (Sprint 10), revised in English for a professional portfolio. The objective is to benchmark the Los Angeles food-service market for a proposed café with robotic waiters.

## Tools
Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook, regular expressions.

## Methodology
- Audited missing values, duplicates and seating counts; retained 9,648 of 9,651 records.
- Compared establishment categories and chain participation.
- Benchmarked seating capacity by category and chain status.
- Normalized street names and assessed geographic concentration and seating distributions.

## Key findings
- Restaurants represent 75.18% of the sample; cafés represent 4.51% (435 locations).
- 61.15% of cafés are classified as chain locations.
- 82.5% of chain locations have 50 seats or fewer.
- Café mean and median capacity are 25 and 21 seats, respectively.
- Wilshire Blvd, W Sunset Blvd and W Pico Blvd have the highest establishment counts after revised address normalization.

## Recommendations
Evaluate a 20–30-seat pilot café, screen candidate corridors using independent demand and cost data, and consider expansion only after validating unit economics and customer retention.

## Limitations
Descriptive data cannot establish profitability, unmet demand or acceptance of robotic service. Street names are approximate; chain identifiers and financial data are unavailable. The analysis is not a current market census.

## Reproduce the analysis
Obtain `rest_data_us_upd.csv` from the original TripleTen course materials (subject to access and redistribution terms) and place it beside the notebook. The dataset is not included in this repository.

```bash
python -m pip install -r requirements.txt
jupyter notebook restaurant_market_analysis.ipynb
```
Run all cells in order. The notebook contains saved outputs for review without the dataset.

## Author
Adélia Bristot — TripleTen academic project, revised for portfolio. Revision includes English translation, consolidated plotting code, improved street normalization and clarified limitations.
