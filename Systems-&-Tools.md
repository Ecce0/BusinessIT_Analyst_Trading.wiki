## Systems and Tools Inventory

| Tool | Purpose | Data it holds or sends | Cost | Risk if it fails | Backup plan |
|---|---|---|---|---|---|
| TradingView | Chart analysis and sending trade orders | Sends entry and exit orders to Tradovate; shows open positions | $360/year (Plus) + $7/month (CME data) | A trade may be left open; unable to trade for the day | Manage trades from Tradovate's web or mobile platform |
| Tradovate | Broker that executes trades and holds funds | Holds the account balance; receives orders; records fills and P&L | $0/month + $0.94 per side | Can't enter or exit trades; open positions at risk | Tradovate's web or mobile app, or call the trade desk to close positions |
| Pine Script strategy | Backtests the strategy against the business rules | Trade list, profit factor, win rate, drawdown | Included with TradingView | A coding error could produce wrong results | Manually check trades against the Business Rules |
| Trade log (Excel) | Records every trade (BR-02) | Date, direction, entry, exit, stop, P&L | Free | Lose trade history and the data for reviews | Export trade history from Tradovate |
| Journal | Weekly review of missed opportunities, bad habits, and what's working | Notes and lessons for the week | Free | Can't tell whether the strategy is working or rules are followed | Review trades in Tradovate's trade history |
| Tableau Public | Visualizes trade performance (KPI Dashboard) | Reads the trade log; shows P&L, win rate, drawdown | Free (Power BI Desktop) | No visual view of performance | Excel charts |
| Lucidchart | Documents process maps | Process steps and decisions | Free plan (3-document limit) | Lose access to editable diagrams | Exported PNGs stored in GitHub; draw.io |
| GitHub | Hosts project documentation and version history | README, wiki pages, images | Free | Lose the portfolio and its history | Keep local copies of the repo and wiki |
| SQL database (Phase 2) | Stores the trade log in tables for querying | Trades (date, entry, exit, P&L) | Free | Can't query trade history | Excel trade log |

**How data moves:** TradingView sends orders → Tradovate executes them → trades are recorded in the trade log → Power BI (and SQL in Phase 2) reads the log for analysis. 