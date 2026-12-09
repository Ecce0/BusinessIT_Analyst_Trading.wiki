# Backtest Rules (MES, 10-minute chart, NYSE EST)

## Long entry
- The 200 EMA is below the 9, 21, and 50 EMAs
- The 9 EMA is above the 21 EMA, the 21 EMA is above the 50 EMA, and the 50 EMA is above the 200 EMA
- The 9 crossed above the 21 AND the 21 crossed above the 50 within the last 9 candles (90 min)
- Enter at the close of the candle where all of the above are true

## Short entry
- The 200 EMA is above the 9, 21, and 50 EMAs
- The 9 EMA is below the 21 EMA, the 21 EMA is below the 50 EMA, and the 50 EMA is below the 200 EMA
- The 9 crossed below the 21 AND the 21 crossed below the 50 within the last 9 candles (90 min)
- Enter at the close of the candle where all of the above are true

## Trade limits
- 1 contract, one trade at a time
- Entries 9:30am to 2:30pm; any open trade is forced closed at 3:00pm
- No more trades for the day once losses reach $250 (excluding commission)
- Costs: $0.94 commission per side, 2 ticks slippage

## Exits (long; short is the mirror)
1R = the distance from entry to the initial stop.
1. Initial stop: the 200 EMA. If 200 EMA is more than 21 points from entry, then the stop is 21 points from entry.
2. Price closes above the 21 EMA: stop moves to the 50 EMA
3. Price closes above the 9 EMA: stop moves to the 21 EMA
4. Price closes 1.25R above the 9 EMA: stop moves to the 9 EMA
- Take profit: 4R above the 9 EMA
- The trade exits at the stop or the target, whichever comes first
- The stop follows the EMA's current price on each candle and never moves backward

## Assumptions
- A "close above" means the 10-minute candle closes above, not just touches (wicks)
- The 1.25R trigger in step 4 is a simplification chosen for the backtest