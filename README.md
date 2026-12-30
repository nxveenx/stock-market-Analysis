# Stock Market Analysis

Two short notebooks that explore a year of stock prices, from November 2022 to November 2023, in Python.

![NIFTY 50 opening and closing prices](images/nifty50-open-close.png)

| Notebook | What it covers |
|---|---|
| [`nifty50.ipynb`](nifty50.ipynb) | Opening and closing prices of the NIFTY 50 index over 247 trading days |
| [`techstock.ipynb`](techstock.ipynb) | Two tickers compared on price, volume and value traded, with 20-day and 50-day moving averages |

**Known issue:** `techstock.ipynb` downloads the ticker `TCS`, which is a US listing and not Tata Consultancy Services. The Indian listing is `TCS.NS` on Yahoo Finance, so the comparison needs a re-run with that ticker.

## Run it

```bash
pip install pandas numpy matplotlib yfinance pandas-datareader notebook
jupyter notebook
```

**Tools:** Python, Pandas, Matplotlib, yfinance
