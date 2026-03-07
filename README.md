# Inflection Engine

This directory contains a skeleton implementation of the **Inflection Engine**, the automation layer for Inflection Point Research. The engine is designed to ingest data from external APIs, classify and score events using domain‑weighted factors, and generate a tabular log and draft reports. The scripts are written in Python and use only standard libraries plus `pandas` and `requests`.

**Note:** Network access is disabled in this environment. The functions in this repository include placeholders where you should add your API keys and enable HTTP requests on your own system. Follow the instructions in the comments to adapt the code for your environment.

## Files

- **inflection_engine.py** — Core module containing classes and functions for data ingestion, event classification, scoring, and report generation.
- **config.json** — Example configuration file defining weights for different signal tiers and domains. Adjust these weights to suit your own scoring model.

## Getting Started

1. **Install dependencies.** This code requires Python 3.8+ and the `pandas` library. You can install `pandas` using pip:

   ```bash
   pip install pandas requests
   ```

2. **Obtain API keys.** To fetch data from external services you must register and obtain API keys for:

   - **SEC EDGAR** — The U.S. Securities and Exchange Commission provides a JSON API for filings and XBRL data via `https://data.sec.gov`. See the [SEC API documentation](https://www.sec.gov/edgar/sec-api-documentation) for details. Supply your API key in the environment or within `inflection_engine.py`.
   - **FRED** — The Federal Reserve Bank of St. Louis provides macroeconomic data via its [FRED API](https://fred.stlouisfed.org/docs/api/). Register for a free API key.
   - **EIA** — The U.S. Energy Information Administration provides energy data via the [EIA Open Data API](https://www.eia.gov/opendata/). Register for a free key.

3. **Edit `config.json`.** Adjust the weights for different signal types and domains according to your framework. For example, you may assign higher weights to capital flows and operational events than to narrative signals.

4. **Run the engine.** Execute the `inflection_engine.py` script to fetch data, process events, and output a CSV containing scored events along with a summary report. Modify the `main` function to specify your time window, relevant endpoints, and scoring thresholds.

## Disclaimer

This repository provides a starting point for automating the data ingestion and signal scoring described in the Inflection Point Research framework. You must implement your own data sources, event definitions, and scoring logic depending on your use case. Always validate the outputs and update the scoring model as you gather real data.
