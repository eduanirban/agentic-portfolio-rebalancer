# Agentic Portfolio Rebalancer

A Python-based tool for automated portfolio rebalancing using configurable strategies and data sources.

## Project Structure

```
agentic-portfolio-rebalancer/
│── README.md
│── requirements.txt
│── config/
│    └── portfolio.json
│── data/                # (empty now)
│── src/
│    ├── paths.py
│    ├── fetch_data.py
│    ├── portfolio_metrics.py
│    ├── plot_data.py
│    └── main.py
```

## Usage

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure your portfolio in `config/portfolio.json`.
3. Run the main script:
   ```bash
   python src/main.py
   ```
