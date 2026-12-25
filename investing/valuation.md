# Valuation

## Screener Query

Profit growth 5Years > 15 AND
Free cash flow 5years > 0 AND
Price to Earning < 20 AND
Sales growth 5Years > 10 AND
Volume 1week average > 5000 AND
OPM 5Year > 10 AND
Return on equity > 10 AND
Return on capital employed > 10 AND
Debt to equity < 1.5 AND
Pledged percentage = 0 AND
Promoter holding > 0

## Maths

### P/E Ratio

```text
P/E Ratio = how many dollars the market is willing to pay today for $1 of current earnings.  
          = PV of all future earnings / current EPS
```

### Future Value When Average Growth Rate is known

Future Value = Current Value * (Average rate of growth for the next N years) ^ N years

Derivation:

- Let current Value = 1.5
- N = 5 years
- Average growth rate for the next 5 years = 6%

(B) Growth rate during the year (in %) = 6%

| Year | Value at the start of the year (A) | Value at the end of the year (A * B / 100) |
|:----:|:----------------------------------:|:------------------------------------------:|
|  1   |                1.5                 |                 1.5 * 1.06                 |
|  2   |             1.5 * 1.06             |            (1.5 * 1.06) * 1.06             |
|  3   |           1.5 * (1.06)^2           |           1.5 * (1.06)^2 * 1.06            | 
|  4   |           1.5 * (1.06)^3           |           1.5 * (1.06)^3 * 1.06            | 
|  5   |           1.5 * (1.06)^4           |           1.5 * (1.06)^4 * 1.06            | 

```text
The final Value at the start of the 6th year = 1.5 * (1.06)^5
                                             = Current Value * (Average Growth Rate for the next N years) ^ N years
```

### Expected price after reducing P/E

Price = P/E * EPS

Usage:
1. If current P/E is 14.8 and the stock price is 144, we can find EPS = 144/14.8 = 9.73
2. If you expect P/E should be 5x, then the expected price should be EPS * expected P/E = 9.73 * 5 = 48.65
