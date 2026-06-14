# Stock Market Performance Analysis (2020-2024)

## Project Overview
End-to-end financial data analysis of 5 major S&P 500 stocks across 5 sectors using Python and SQL.

## Stocks Analyzed
- AAPL (Technology)
- JPM (Finance)
- XOM (Energy)
- JNJ (Healthcare)
- AMZN (Consumer/Retail)

## Dataset
- Source: Yahoo Finance via yFinance API (live data, no manual download)
- Records: 1,257 trading days per stock (6,285 total rows)
- Period: January 2020 - December 2024

## Tools Used
- Python, Pandas - data wrangling and analysis
- yFinance API - live stock data fetching
- Matplotlib, Seaborn - 6 professional visualizations
- SQLite - SQL query layer
- Jupyter Notebook - development environment

## Key Findings
1. AAPL was the best long-term performer, growing 350% from base price over 5 years
2. 2022 was the worst year across all stocks - JPM lost 56% annualized due to interest rate hikes
3. AAPL and JPM had the highest correlation (0.59) while JPM and AMZN were least correlated (0.13)
4. XOM peaked at $164 in April 2022 driven by oil price surge after Russia-Ukraine war
5. AAPL average price grew consistently from $92 (2020) to $205 (2024) every single year

## Visualizations
1. Stock Price Performance (2020-2024)
2. Normalized Performance (Base=100)
3. AAPL Moving Averages (50-day and 200-day)
4. Stock Returns Correlation Heatmap
5. Relative Strength Index (RSI) - All Stocks
6. Annual Returns by Stock (%)

## Project Structure
stock_market_analysis/
- data/
- notebooks/01_stock_analysis.ipynb
- outputs/charts/ (6 chart PNG files)
- README.md

## How to Run
1. Clone the repo
2. Install dependencies: pip install pandas matplotlib seaborn yfinance jupyter
3. Open notebooks/01_stock_analysis.ipynb in Jupyter
4. Run all cells - data fetches live from Yahoo Finance
