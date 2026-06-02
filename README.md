# Fundamentals-Based Equity Screen

Summer quant research notebook using WRDS, Compustat, and CRSP.

## Overview

This notebook screens equities using quarterly fundamentals, valuation discipline, and growth criteria, then maps selected companies to CRSP identifiers for return backtesting.

## Methods

- WRDS data access
- Compustat quarterly fundamentals extraction
- Market value filter
- Positive operating cash flow filter
- P/E ratio filter
- Year-over-year revenue growth calculation
- Year-over-year net income growth calculation
- Composite ranking by growth percentiles
- GVKEY to CRSP PERMNO/ticker mapping
- Equal-weighted monthly return backtest
- CRSP value-weighted benchmark comparison

## Artifact

- `fundamentals-equity-screen.ipynb`: research notebook

## Backtest Snapshot

- Total return: 654.00%
- Annualized return: 25.41%
- Annualized volatility: 20.59%
- Sharpe ratio: 1.14
