# Business Case: Turning a Trading Hobby into a Small Business

## 1. Executive Summary
This business case evaluates whether an intraday futures trading strategy can support turning my trading hobby into a small business. It compares three options, outlines the expected costs, benefits, and risks, and uses backtest results to support a final go/no-go recommendation. The recommendation is a conditional go: paper trade for 45 days before risking capital.

## 2. Problem / Opportunity Statement
**Problem:** I enjoy trading, but I've yet to gather evidence that my strategy is actually profitable, or at least consistent enough, to support a business. Without this evidence, blindly continuing could turn trading into an expensive hobby rather than a source of income.

**Opportunity:** If the strategy shows consistent profit after costs, trading could become a structured business that generates income and moves me toward working for myself.

## 3. Business Objectives
1. Net profit of $2,000 per month after costs, for 3 months in a row
2. Profit factor of at least 2.0
3. Maximum drawdown no larger than $750
4. Follow the $250 daily loss limit on 100% of trading days

## 4. Options Considered

**Option 1: Keep trading as a hobby** - Continue trading as I do now, without a formal business structure.
- **Pro:** Low cost and low pressure, with no business setup or ongoing business expenses.
- **Con:** Requires being at my laptop for the entire trading session, which takes significant time and mental energy without producing reliable income.

**Option 2: Trade my own capital as a business** - Fund a business trading account with my own capital and trade the strategy live.
- **Pro:** I keep 100% of the profits and stay in full control. Having real capital at stake also reinforces discipline with my risk management rules.
- **Con:** Requires a minimum of $2,500 in starting capital. Without proof that the strategy is profitable, this is a significant financial risk, with no guarantee of profit or even breaking even.

**Option 3: Phased launch** - Paper trade the strategy in TradingView for 45 days. If it meets the business objectives, switch to my own capital for the next 45 days.
- **Pro:** Tests the strategy in real market conditions before any money is at risk, which lowers the financial risk of launching.
- **Con:** No income during the paper trading period. Paper trading also feels different from trading real money, which can affect decisions and skew results.

## 5. Analysis Approach
To evaluate the options, I will backtest the strategy over a 90-day period (9/1/26–11/30/26) and review the following metrics:
- Net profit/loss
- Profit factor
- Win rate
- Average win vs. average loss
- Maximum drawdown

These results will be compared against the expected costs of running the business to determine whether profits outweigh costs and losses.

## 6. Cost-Benefit Analysis

### Estimated Costs
Costs assume a single-member LLC (see Assumptions).

| Cost | Amount | Frequency |
|------|--------|-----------|
| LLC filing (Articles of Organization) | $125 | One-time |
| LLC annual report | $202 | Yearly |
| Tax preparation (CPA) | $450–$750 | Yearly |
| TradingView Plus plan | $360 | Yearly |
| CME real-time market data (TradingView add-on) | $7 | Monthly |
| Tradovate (broker) platform fee | $0 | Monthly |
| Commissions (all-in, Tradovate Free plan) | MES : $0.94 per side / $1.88 per round trip (per contract) | Avg $19.43 monthly |
| Internet | $65 | Monthly |
| Equipment | $0 (using current laptop) | N/A |
| Trading capital | $2,500 | One-time |

- **Total Startup Cost:** $2,625 (LLC filing $125 + trading capital $2,500). TradingView Plus is counted in the yearly operating cost. The $2,500 is trading capital, not an expense.
- **Total Monthly Cost:** $72 (CME data $7 + internet $65), plus commission $19.43
- **Total Yearly Operating Cost:** $1,876–$2,176, plus commissions $233.16

### Expected Benefits
- **Financial:** In the backtest, the strategy averaged about $478/month after trading costs, compared with about $170–$190/month in business costs. This means it covered its costs on average, but it didn't meet my $2,000/month goal (best month: $961). Profits improved each month (-$162, $636, $961), but 3 months isn't enough data to estimate income, so I'll treat any income as supplemental until paper trading shows otherwise.
- **Non-financial:** A more refined structure for trading, discipline, and progress toward self-employment (or employment as an IT/Business Analyst per this project)

### Return on Investment (ROI)
ROI is shown as 3 scenarios instead of one forecast, because the backtest covers only 3 months. Trading results are after commissions. Year-1 business costs are $2,001–$2,301 (LLC filing, tax preparation, TradingView, data, and internet).

| Scenario | Monthly trading profit | Yearly trading profit | Year-1 profit after business costs |
|---|---|---|---|
| Weak (like September) | -$162 | -$1,944 | -$3,945 to -$4,245 |
| Backtest average | $478 | $5,736 | $3,435 to $3,735 |
| Business objective | $2,000 | $24,000 | $21,699 to $21,999 |

The business breaks even at about $170–$190 per month in trading profit. The backtest avg is above that, and September's result is below it, which is why I recommend paper trading before risking capital.

## 7. Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Market volatility from current events | Medium | Check news and the economic calendar (e.g., FOMC meeting dates) each morning; sit out high-volatility days |
| Loss of starting capital ($2,500) | High | Follow the $250 daily loss limit; pause trading if drawdown reaches $750; sit out choppy market days |
| Strategy is unprofitable or only breaks even | Medium | Use the phased launch; compare results against the business objectives monthly; make a go/no-go decision at day 45 |
| Tax surprises (first business) | High | Meet with a CPA before launching; set aside a fixed percentage of profits each quarter for estimated tax payments |
| Backtest results don't hold up in live trading (settings were tuned on the same 3 months; small sample of 31 trades) | High | Paper trade the same rules, unchanged, for 45 days before risking capital; don't change settings during the test |

**Analysis limitation:** The backtest covers only the EMA rules. Supertrend, Fair Value Gaps, and Support/Resistance levels are excluded, so live results could differ from backtest results. Also, the stop-loss ladder was simplified for testing, so live results could differ further from backtest results.

## 8. Recommendation
**Conditional go.** The strategy met 3 out of 4 objectives (profit factor 2.95, max drawdown $333, daily loss limit followed), but it did not reach $2,000/month; my best month was $961. Because the backtest covers only three months in a downtrend market, I recommend paper trading the same EMA rules for 45 days before risking my own capital. I'll move to live trading only if the paper results meet the objectives at a $2,000/month pace (about $3,000 over the 45 days). If they don't, I'll pause and reassess before spending money on an LLC and a funded account.

## 9. Implementation Plan
The recommendation is a "conditional go." The next steps are:

**Stage 1: Paper trade (45 days)**

1. Trade with paper money in TradingView for 45 days, using the same EMA rules and unchanged settings
2. Log every trade in a structured format from day 1 to support future performance analysis (see Phase 2: SQL)

**Stage 2: Decision checkpoint (day 45)**

3. Review and analyze the PnL (profits and losses) against the business objectives: a $2,000/month pace (about $3,000 over 45 days), profit factor of at least 2.0, max drawdown no larger than $750, and the $250 daily loss limit followed on every trading day
4. If the objectives are met, move to Stage 3. If they're not, pause and reassess before spending money on an LLC and a funded account

**Stage 3: Launch (only if "go")**

5. Meet with a CPA to plan for quarterly estimated tax payments and get advice on the business structure before trading live
6. Form a single-member LLC in North Carolina (unless the CPA recommends a different structure)
7. Set up business accounts: business name, EIN, business email, business bank account, business brokerage account, and business trading platform account
8. Fund the account with $2,500 and trade live with 1 contract, tracking progress toward the objective of 3 months in a row at $2,000/month

## 10. Assumptions and Constraints

**Assumptions**
- Costs assume a single-member LLC
- Backtest results reasonably reflect live trading
- An S Corp election may be worth revisiting once profits are consistently high

**Constraints**
- Trading only occurs between 9:30am and 3:00pm
- Max daily loss of $250
- 1 contract per trade, micros only (MES)
- Starting capital of $2,500