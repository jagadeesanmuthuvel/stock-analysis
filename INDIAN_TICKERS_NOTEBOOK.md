# Indian Stock Market Ticker Extraction Notebook

## 📓 Notebook Created: `stock_analysis_tutorial.ipynb`

### ✅ What the Notebook Does

This comprehensive notebook extracts ticker symbols from the Indian stock market using multiple sources:

#### 🎯 Data Sources:

1. **NSE (National Stock Exchange)**
   - Fetches official equity list from NSE India
   - ~2000+ stocks
   - Format: `SYMBOL.NS` (e.g., `RELIANCE.NS`)

2. **BSE (Bombay Stock Exchange)**
   - Retrieves listed securities from BSE API
   - ~5000+ stocks
   - Format: `CODE.BO` (e.g., `500325.BO`)

3. **Popular Stocks Curated List**
   - 80+ major stocks across 11 sectors
   - Banking, IT, Energy, Auto, Pharma, FMCG, etc.
   - Manually curated with correct yfinance symbols

### 📋 Notebook Sections:

1. **Import Libraries** - pandas, requests, BeautifulSoup, yfinance
2. **Extract NSE Tickers** - Download NSE equity list
3. **Extract BSE Tickers** - Fetch BSE securities via API
4. **Indian Indices** - Alternative method using major indices
5. **Popular Stocks** - 80+ curated stocks across sectors
6. **Combine Sources** - Master list with all unique tickers
7. **Validate Tickers** - Test random samples with yfinance
8. **Save to CSV** - Export to `data/indian_stock_tickers.csv`
9. **Visualize Data** - Charts showing distribution
10. **Summary** - Usage examples and next steps

### 🚀 How to Use:

```bash
# Open the notebook
jupyter notebook notebooks/stock_analysis_tutorial.ipynb

# Or in VS Code
# Just open the .ipynb file
```

### 📊 Expected Output:

The notebook will generate:
- `data/indian_stock_tickers.csv` - Complete ticker list
- `data/ticker_summary.txt` - Summary information
- Visualizations showing stock distribution

### 🎯 Features:

✅ **Multiple data sources** for comprehensive coverage
✅ **Error handling** for API failures
✅ **Validation** with yfinance
✅ **Deduplication** of tickers
✅ **CSV export** for easy use
✅ **Visualizations** of data
✅ **Sector categorization** for popular stocks

### 📈 Sample Stocks Included:

**Banking:** HDFCBANK.NS, ICICIBANK.NS, SBIN.NS, AXISBANK.NS
**IT:** TCS.NS, INFY.NS, WIPRO.NS, HCLTECH.NS
**Energy:** RELIANCE.NS, ONGC.NS, BPCL.NS
**Auto:** MARUTI.NS, TATAMOTORS.NS, M&M.NS
**Pharma:** SUNPHARMA.NS, DRREDDY.NS, CIPLA.NS
**FMCG:** HINDUNILVR.NS, ITC.NS, NESTLEIND.NS

And many more across all major sectors!

### 💡 Usage After Running:

```python
# Load the extracted tickers
import pandas as pd
tickers = pd.read_csv('data/indian_stock_tickers.csv')

# Get all NSE tickers
nse_tickers = tickers[tickers['EXCHANGE'] == 'NSE']['TICKER'].tolist()

# Fetch data for any stock
import yfinance as yf
stock = yf.Ticker('RELIANCE.NS')
data = stock.history(period='1y')
```

### 📝 Notes:

- NSE tickers use `.NS` suffix (e.g., `RELIANCE.NS`)
- BSE tickers use `.BO` suffix (e.g., `500325.BO`)
- Some APIs may require headers/cookies for access
- Fallback to curated list if APIs are blocked
- All dependencies already installed in your environment

### 🎊 Ready to Run!

Simply open the notebook and execute all cells. The notebook will:
1. Try to fetch from official sources
2. Fall back to curated list if needed
3. Validate the tickers
4. Save everything to CSV
5. Create visualizations

**Your Indian stock market ticker database will be ready in minutes!** 🚀📈
