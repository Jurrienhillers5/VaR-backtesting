# Backtesting Value-at-Risk Models

## Question
Which method for estimating 1-day 99% Value-at-Risk and Expected
Shortfall is most reliable for a diversified portfolio, and how
can we tell?

## Data and portfolio
- Assets: (list tickers and what each represents)
- Period: (start date – end date)
- Weights: equal
- Source: Yahoo Finance via yfinance

## Methods
1. Historical simulation
2. Parametric (Student-t)
3. GARCH(1,1)-filtered

## Results
(Summary table of exceptions per method, key charts)

## Conclusion
(Which method worked best, when it failed, and why)

## Limitations
(For example: equal weights, no currency risk, one portfolio)

## How to run
pip install -r requirements.txt
Then run the notebooks in order from notebooks/.