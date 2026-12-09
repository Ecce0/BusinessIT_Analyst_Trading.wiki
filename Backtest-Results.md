## Strategies Compared
| Input | Strategy A | Strategy B |
|---|---|---|
| Chart timeframe | 10-minute | 5-minute |
| Max stop distance | 21 points | 21 points |
| Take profit (R above/below 9 EMA) | 4R | 5R |
| Move stop to 9 EMA at (R from 9 EMA) | 1.25R | 2R |
| Lookback | 9 candles (90 minutes) | 15 candles (75 minutes) |
| Data covered by trades | 9/3/26 – 11/30/26 | 10/19/26 – 11/30/26 |
*R = the distance from entry to the initial stop, measured in points

## Returns vs. Drawdown
Strategy A earned $1,434 with the worst drawdown of $333, which is $4.31 earned for every $1 of drawdown. Strategy B scored higher on this measure at 5.52 (about $5.52 earned per $1 of drawdown), but it only covers about 6 weeks of data. Also, it won 36.8% of the time vs 51.6% for Strategy A. I chose Strategy A because it has a higher win rate, a shorter losing streak, and a longer test period. This makes it the more reliable strategy.

| Metric | Strategy A | Strategy B |
|---|---|---|
| Total return | $1,434 | $1,452 |
| Max drawdown | $333 | $263 |
| Return / drawdown | 4.31 | 5.52 |
| Profit factor | 2.95 | 2.83 |
| Win rate | 51.6% | 36.8% |
| Longest losing streak | 3 | 5 |

## Strategy A
![Strategy A - 10-minute, P&L $1,434.22](https://github.com/Ecce0/BusinessIT_Analyst_Trading/blob/main/StrategyA.png?raw=true)

## Strategy B
![Strategy B - 5-minute, P&L $1,452.31](https://github.com/Ecce0/BusinessIT_Analyst_Trading/blob/main/StrategyB.png?raw=true)

## Trade Statistics
| Trade Statistic | Strategy A |
|---|---|
| Total trades | 31 |
| Winning trades | 16 (51.6%) |
| Average win | $135.62 |
| Average loss | $49.05 |
| Expectancy (average profit per trade) | $46.27 |
| Longest winning streak | 4 |
| Longest losing streak | 3 |

Over 90 days, 31 trades were taken and 16 of them were profitable. My average win is $86.57 more than my average loss, and I make about $46.27 per trade on average. To reach $2,000 a month at that rate, I would need about 43 trades a month, but I'm currently taking about 10. At the current pace, I would need to avg about $200 per trade. The positive profit per trade shows promise, and more qualifying trades or larger winners could move me closer to the $2,000 target, but any changes would need to be tested on new data first.


## Business Objectives Review
| Business Objective | Target | Strategy A Result | Met? |
|---|---|---|---|
| Monthly net profit, 3 months in a row | $2,000 per month | 0 of 3 months at $2,000 (best month: $961) | ❌ |
| Profit factor | At least 2.0 | 2.95 | ✅ |
| Maximum drawdown | No more than $750 | $333 | ✅ |
| Daily loss limit followed | 100% of trading days | Worst day: -$111.88 (rule enforced by the script) | ✅ |


### In Summary
The profit factor, maximum drawdown, and daily loss limit objectives were all met over the 3-month period. However, the most important objective was not met: net profit of $2,000 per month. My best month was $961, which is less than half of the target. I do see steady progression over time (-$162, $636, $961), so I believe the best course of action is to paper trade for the next 45 days, then switch to live trading if the results meet the $2,000 per month target.

## Limitations
During the test period, the market was in a downtrend. My strategy performed better on short trades than long trades, so in an uptrend market the results may be different.

I adjusted the inputs several times after seeing results (stop distance, take profit targets, timeframe, etc). Because those settings were tuned on the same data, there's a good chance the results would be weaker on new data.

There were only 31 trades over approx. 14 weeks, which is a small sample and not ideal. A few large wins produced most of the profit; without the three biggest wins, the results were close to break-even.