# Simple Moving Average Crossover Backtest on IBM

A small Python backtest of a 5-day / 20-day simple moving average (SMA) crossover strategy on IBM daily prices, compared against buy-and-hold. Over the 81 trading days tested, the strategy lost money while buy-and-hold made a small gain.

## Strategy

- **Long** when the 5-day SMA of the close is above the 20-day SMA. Otherwise **flat** (in cash).
- The signal is shifted forward by one day, so each day's position uses the previous day's signal and never today's close (no lookahead).
- Position size is all-or-nothing: 100% invested or 0%, no leverage.
- The strategy's daily returns are compared with buy-and-hold (holding IBM the whole time) over the same days.

## Data

`IBM_daily_data.csv` holds 100 daily rows of IBM prices from 2026-04-02 to 2026-08-25 (columns: `date, open, high, low, close, volume`), taken from the Alpha Vantage `TIME_SERIES_DAILY` API.

The 20-day average needs 20 closing prices, so results are reported from 2026-04-30 onward: 81 trading days.

## How to run

```
pip install pandas numpy
python backtest_strategy.py
```

Run it from the repository folder, because the script reads `IBM_daily_data.csv` from the current directory. It prints the results table, the number of position changes, and the correlation with buy-and-hold, and writes `backtest_detail.csv` (day-by-day table) and `backtest_results.csv` (summary table) to the same folder.

## Results

81 trading days, 2026-04-30 to 2026-08-25, 5 position changes.

| | Total return | Max drawdown | Sharpe |
|---|---|---|---|
| SMA strategy | -20.76% | -40.50% | -0.95 |
| Buy-and-hold | +3.12% | -37.50% | 0.50 |

The strategy's daily returns have a correlation of 0.858 with buy-and-hold's.

## Limitations

- Only 81 days and 5 position changes, so this shows how the strategy behaved in that window, not whether it works in general.
- One stock (IBM).
- No transaction costs or slippage.
- Cash earns nothing, and the Sharpe ratio uses a 0% risk-free rate.
- The 5 and 20 day windows were not tuned or tested on separate data.
- The sample includes IBM's one-day drop of about 25% on 2026-07-14, and the strategy was long that day.
