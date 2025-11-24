# Stock Analysis Project - Quick Reference

## Project Overview
A complete stock market analysis toolkit built with Python and UV package manager.

## Environment Setup
- **Python Version**: 3.13
- **Package Manager**: UV (modern, fast Python package manager)
- **Virtual Environment**: `.venv` (automatically created)

## Project Structure
```
stock-analysis/
├── stock_analysis/              # Main library package
│   ├── __init__.py             # Package initialization
│   ├── data_fetcher.py         # Stock data fetching (yfinance)
│   ├── analyzer.py             # Technical analysis & indicators
│   ├── visualizer.py           # Chart creation & visualization
│   ├── utils.py                # Utility functions
│   └── config.py               # Configuration settings
│
├── examples/                    # Usage examples
│   ├── basic_analysis.py       # Basic stock analysis
│   └── advanced_analysis.py    # Advanced strategies & signals
│
├── notebooks/                   # Jupyter notebooks
│   └── stock_analysis_tutorial.ipynb
│
├── tests/                       # Unit tests
│   ├── test_data_fetcher.py
│   └── test_analyzer.py
│
├── data/                        # Data storage (gitignored)
├── main.py                      # Quick start script
├── pyproject.toml              # Project & dependency config
├── README.md                    # Full documentation
└── requirements.txt            # Dependency reference

```

## Quick Commands

### Activate Virtual Environment
```powershell
# PowerShell
.venv\Scripts\Activate.ps1

# CMD
.venv\Scripts\activate.bat
```

### Run Scripts
```bash
# Quick start demo
uv run main.py

# Basic analysis example
uv run examples/basic_analysis.py

# Advanced analysis example
uv run examples/advanced_analysis.py

# Run tests
uv run pytest
```

### Package Management
```bash
# Add new package
uv add package-name

# Add development package
uv add package-name --dev

# Sync dependencies
uv sync

# Update packages
uv sync --upgrade
```

## Key Features

### 1. Data Fetcher (`data_fetcher.py`)
- Fetch historical stock data
- Get company information
- Retrieve financial statements
- Get dividends, splits, recommendations
- Multi-ticker support

### 2. Analyzer (`analyzer.py`)
- **Moving Averages**: SMA, EMA
- **Momentum**: RSI, MACD
- **Volatility**: Bollinger Bands, Historical Volatility
- **Returns**: Daily, Cumulative, Sharpe Ratio
- **Summary Statistics**: Comprehensive metrics

### 3. Visualizer (`visualizer.py`)
- Price history plots
- Candlestick charts
- Moving average overlays
- Technical indicator dashboards
- Correlation heatmaps
- Returns distribution

### 4. Utilities (`utils.py`)
- Portfolio performance metrics
- Risk metrics (Sortino, Calmar, Information Ratio)
- Data resampling
- Outlier removal
- Data export/import

## Example Usage

### Basic Analysis
```python
from stock_analysis import StockDataFetcher, StockAnalyzer, StockVisualizer

# Fetch data
fetcher = StockDataFetcher("AAPL")
data = fetcher.get_historical_data(period="1y")

# Analyze
analyzer = StockAnalyzer(data)
data_with_indicators = analyzer.add_all_indicators()
stats = analyzer.get_summary_statistics()

# Visualize
visualizer = StockVisualizer(data_with_indicators, "AAPL")
visualizer.plot_technical_indicators()
```

### Compare Stocks
```python
tickers = ["AAPL", "MSFT", "GOOGL"]
fetcher = StockDataFetcher("AAPL")
all_data = fetcher.get_multiple_tickers(tickers, period="1y")

# Analyze each
for ticker, data in all_data.items():
    analyzer = StockAnalyzer(data)
    stats = analyzer.get_summary_statistics()
    print(f"{ticker}: {stats['Total Return']:.2f}%")
```

### Find Trading Signals
```python
analyzer = StockAnalyzer(data)
data = analyzer.add_all_indicators()
latest = data.iloc[-1]

# Check signals
if latest['RSI'] < 30:
    print("Oversold - potential BUY")
elif latest['RSI'] > 70:
    print("Overbought - potential SELL")
```

## Installed Packages

### Core Analysis
- `yfinance` - Stock data API
- `pandas` - Data manipulation
- `numpy` - Numerical computing
- `ta-lib` - Technical analysis

### Visualization
- `matplotlib` - Static plots
- `seaborn` - Statistical plots
- `plotly` - Interactive charts

### Machine Learning
- `scikit-learn` - ML algorithms

### Web & Data
- `requests` - HTTP requests
- `beautifulsoup4` - Web scraping

### Development
- `pytest` - Testing framework

## Configuration (`config.py`)
- Default tickers and periods
- Technical indicator parameters
- Popular stock lists (TECH, FINANCE, HEALTHCARE, etc.)
- Sector ETFs
- Visualization settings

## Testing
```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_analyzer.py

# Run with verbose output
uv run pytest -v
```

## Next Steps

1. **Explore Examples**: Check `examples/` folder for real-world usage
2. **Try Jupyter Notebook**: Open `notebooks/stock_analysis_tutorial.ipynb`
3. **Customize Analysis**: Modify parameters in `config.py`
4. **Add New Features**: Extend the library in `stock_analysis/`
5. **Write Tests**: Add tests in `tests/` folder

## Tips

- Use `uv run` to execute scripts (automatically uses the virtual environment)
- All data fetching requires internet connection
- Visualizations work best in Jupyter notebooks or interactive environments
- Save charts using the `save_path` parameter in visualizer methods
- Check yfinance documentation for additional data fields

## Troubleshooting

### Import Errors
```bash
# Sync dependencies
uv sync
```

### No Data Retrieved
- Check internet connection
- Verify ticker symbol is correct
- Try a different time period

### Plotting Issues
- Ensure matplotlib backend is configured
- For Jupyter, use `%matplotlib inline`
- Save to file instead of displaying: `save_path="output.png"`

## Resources

- **yfinance**: https://github.com/ranaroussi/yfinance
- **UV**: https://github.com/astral-sh/uv
- **pandas**: https://pandas.pydata.org/
- **plotly**: https://plotly.com/python/

## Disclaimer

This tool is for educational purposes only. Not financial advice. Always do your own research before making investment decisions.
