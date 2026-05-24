# polymarket-data
A minimal, dependency-light client for fetching public market data from Polymarket.

## Installation
```bash
pip install polymarket-data
```

## Usage
```python
from polymarket_data import get_market_data
data = get_market_data("ETH-USD-2026")
print(data)  # {'price': '0.50', 'volume': '100000'}
```
> Only uses public endpoints. No authentication required.