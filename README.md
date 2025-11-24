# Stock Analysis Project 📈

A comprehensive Python library for stock market data analysis, technical indicators, and visualization built with modern tools and best practices.

## Features

- **Data Fetching**: Pull historical stock data using yfinance
- **Technical Analysis**: Calculate 15+ technical indicators including:
  - Moving Averages (SMA, EMA)
  - RSI (Relative Strength Index)
  - MACD (Moving Average Convergence Divergence)
  - Bollinger Bands
  - Volatility and Returns
- **Visualization**: Create interactive and static charts:
  - Candlestick charts
  - Technical indicator dashboards
  - Correlation heatmaps
  - Returns distribution
- **Portfolio Analysis**: Compare multiple stocks and sectors

## Installation

This project uses [UV](https://github.com/astral-sh/uv) for dependency management.

```bash
# The environment and dependencies are already set up!
# To activate the virtual environment:
# On Windows PowerShell:
.venv\Scripts\Activate.ps1

# On Windows CMD:
.venv\Scripts\activate.bat

# On Linux/Mac:
source .venv/bin/activate
```

## Quick Start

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

Run the main script:
```bash
uv run main.py
```

## Project Structure

```
stock-analysis/
├── stock_analysis/          # Main library package
│   ├── __init__.py
│   ├── data_fetcher.py     # Data fetching from yfinance
│   ├── analyzer.py         # Technical analysis
│   └── visualizer.py       # Visualization tools
├── examples/               # Example scripts
│   ├── basic_analysis.py   # Basic usage examples
│   └── advanced_analysis.py # Advanced strategies
├── notebooks/              # Jupyter notebooks
├── data/                   # Data storage
├── tests/                  # Unit tests
├── main.py                 # Quick start script
└── pyproject.toml          # Project configuration
```

## Examples

### Basic Stock Analysis
```bash
uv run examples/basic_analysis.py
```

### Advanced Trading Signals
```bash
uv run examples/advanced_analysis.py
```

## Available Indicators

- **Moving Averages**: SMA (20, 50, 200), EMA (12, 26)
- **Momentum**: RSI, MACD
- **Volatility**: Bollinger Bands, Historical Volatility
- **Performance**: Daily Returns, Cumulative Returns, Sharpe Ratio

## Dependencies

- **yfinance**: Stock data fetching
- **pandas**: Data manipulation
- **numpy**: Numerical computations
- **matplotlib**: Static visualizations
- **seaborn**: Statistical visualizations
- **plotly**: Interactive charts
- **ta-lib**: Technical analysis library
- **scikit-learn**: Machine learning tools
- **beautifulsoup4**: Web scraping (for additional data sources)

## Usage Examples

### Fetch Stock Info
```python
fetcher = StockDataFetcher("MSFT")
info = fetcher.get_info()
print(f"Company: {info['longName']}")
print(f"Sector: {info['sector']}")
```

### Compare Multiple Stocks
```python
tickers = ["AAPL", "MSFT", "GOOGL"]
fetcher = StockDataFetcher("AAPL")
data = fetcher.get_multiple_tickers(tickers, period="6mo")
```

### Find Trading Signals
```python
analyzer = StockAnalyzer(data)
data = analyzer.add_all_indicators()

# Check RSI
if data['RSI'].iloc[-1] < 30:
    print("Oversold - Potential BUY signal")
```

## Development

### Adding Dependencies
```bash
uv add package-name
```

### Running Tests
```bash
uv run pytest
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License

## Disclaimer

This tool is for educational purposes only. Not financial advice. Always do your own research before making investment decisions.