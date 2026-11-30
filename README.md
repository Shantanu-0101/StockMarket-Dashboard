# Stock Market Analysis & Dashboard

Five years of daily prices (Nov 2021 – Oct 2026) for five large NIFTY 50 companies and the NIFTY 50 index: collected with Python, cleaned, explored in a Jupyter notebook, and presented in an interactive Power BI dashboard.

## Questions it answers
- Which stocks grew the most, and did any beat the NIFTY 50 index?
- How risky is each stock, and did more risk bring more return?
- Which stocks move together?
- What caused the biggest single-day moves?

## Stocks covered
| Ticker | Company | Sector |
|---|---|---|
| RELIANCE | Reliance Industries | Energy & conglomerate |
| TCS | Tata Consultancy Services | IT services |
| INFY | Infosys | IT services |
| HDFCBANK | HDFC Bank | Banking |
| ICICIBANK | ICICI Bank | Banking |
| NIFTY50 | NIFTY 50 index | Benchmark |

## Key results
| Stock | Total return | Annual volatility |
|---|---|---|
| ICICIBANK | +80.79% | 19.54% |
| NIFTY50 | +28.58% | 13.85% |
| RELIANCE | +1.35% | 22.34% |
| HDFCBANK | −7.76% | 21.04% |
| TCS | −16.85% | 22.85% |
| INFY | −20.67% | 26.28% |

Only ICICI Bank beat the index, and it did so with less risk than the other stocks. The two IT stocks are the most closely linked pair (correlation 0.74).

## Project files
| File | Contents |
|---|---|
| `data/raw_stock_data.csv` | Untouched download from Yahoo Finance (7,416 rows) |
| `data/clean_stock_data.csv` | Cleaned data with returns, moving averages and volatility (7,415 rows) |
| `EDA.ipynb` | Data collection, cleaning and 9 EDA charts with findings |
| `dashboard.pbix` | Power BI dashboard: Performance and Risk & Trading pages |
| `report.pdf` | Full project report (`report.docx` is the editable Word version) |

## Tools
Python (yfinance, pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook, Power BI Desktop (Power Query, DAX), Git & GitHub.

## How to run
1. Install the libraries: `pip install yfinance pandas numpy matplotlib seaborn jupyter`
2. Open `EDA.ipynb` and run all cells. It downloads the data and recreates both CSV files.
3. Open `dashboard.pbix` in Power BI Desktop. If the file path differs on your machine, point the data source to `data/clean_stock_data.csv` (Transform data → Data source settings).

*Historical analysis only, not investment advice.*
