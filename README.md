# How do ASX stocks react to earnings?

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Projesh-Sardar/asx-earnings-reaction/blob/main/asx-earnings-reaction.ipynb)

An event study in Python that asks: **how much bigger are share price moves on earnings day than on an ordinary day?**

**Scope:** 5 ASX companies and 20 earnings results, February 2025 to August 2026. The same code works for more companies: add their dates to the table in section 3.

## Main finding

Across these five companies, the average earnings-day move was **about 5 times** the size of an ordinary-day move.

- 14 of 20 results moved the stock more than twice its usual daily noise
- Direction was split: 9 up, 11 down
- The median reaction was 3.5 times usual daily noise

![Earnings-day moves by company](earnings-day-moves.png)

| Company | Mean | Median | Ordinary day | Mean ÷ ordinary |
|---|---|---|---|---|
| JB Hi-Fi | 5.38 | 5.52 | 0.73 | 7.4 |
| IAG | 5.00 | 3.97 | 0.74 | 6.8 |
| QBE | 4.10 | 4.04 | 0.73 | 5.6 |
| CBA | 2.57 | 2.82 | 0.76 | 3.4 |
| Suncorp | 2.14 | 1.96 | 0.74 | 2.9 |

The first three number columns show the size of a move divided by the stock's usual daily noise.

## Method

1. **Learn what is normal.** Regress the stock's daily returns on the ASX 200 over 120 trading days, ending 10 days before the result.
2. **Find the abnormal return.** Subtract the return the market explains from the actual return on earnings day.
3. **Scale it.** Divide the size of the abnormal return by the stock's usual daily noise (the standard deviation of its abnormal returns in the same window).
4. **Compare.** Score every other trading day the same way to get an ordinary-day baseline.

## Limitations

- **Small sample:** four results per company, and four of the five companies are financials
- **Overlapping dates:** some companies report on the same day, so results are not fully independent
- **Mixed news:** some days carry other announcements, such as JB Hi-Fi's CEO change in August 2025
- **Baseline:** ordinary days still include results from before 2025
- **No significance test yet**

## Run it

Click **Open in Colab** above, then **Runtime → Run all**. To run it locally:

```bash
pip install -r requirements.txt
jupyter notebook asx-earnings-reaction.ipynb
```

Prices are downloaded from Yahoo Finance when you run it, so small differences are possible.

## Files

| File | What it is |
|---|---|
| `asx-earnings-reaction.ipynb` | The full analysis |
| `earnings_dates.csv` | The 20 results announcement dates |
| `results.csv` | Beta, abnormal return and score for each result |
| `earnings-day-moves.png` | The chart above |

## Possible extensions

- More companies and sectors
- A statistical significance test
- A comparison by sector

*A learning project. Not financial advice.*
