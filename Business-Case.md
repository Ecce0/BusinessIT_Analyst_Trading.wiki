# Business Case: Turning a Trading Hobby into a Small Business

## 1. Executive Summary
This business case evaluates whether an intraday futures trading strategy can support turning my trading hobby into a small business. It compares three options, outlines the expected costs, benefits, and risks, and uses backtest results to support a final go/no-go recommendation.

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
| Commissions (all-in, Tradovate Free plan) | MES & MYM : $0.94 per side / $1.88 per round trip (per contract) | Per trade (monthly total pending backtest) |
| Internet | $65 | Monthly |
| Equipment | $0 (using current laptop) | N/A |
| Trading capital | $2,500 | One-time |

- **Total Startup Cost:** $2,985 (LLC filing $125 + trading capital $2,500 + TradingView Plus $360)
- **Total Monthly Cost:** $72 (CME data $7 + internet $65), plus commissions
- **Total Yearly Operating Cost:** $1,876–$2,176, plus commissions

### Expected Benefits
- **Financial:** Expected net profit after costs (pending backtest)
- **Non-financial:** A more refined structure for trading, discipline, and progress toward self-employment

### Return on Investment (ROI)
[pending backtest]

## 7. Risks and Mitigation

| Risk | Impact | Mitigation |
|------|--------|------------|
| Market volatility from current events | Medium | Check news and the economic calendar (e.g., FOMC meeting dates) each morning; sit out high-volatility days |
| Loss of starting capital ($2,500) | High | Follow the $250 daily loss limit; pause trading if drawdown reaches $750; sit out choppy market days |
| Strategy is unprofitable or only breaks even | Medium | Use the phased launch; compare results against the business objectives monthly; make a go/no-go decision at day 45 |
| Tax surprises (first business) | High | Meet with a CPA before launching; set aside a fixed percentage of profits each quarter for estimated tax payments |

**Analysis limitation:** The backtest covers only the EMA rules. Supertrend, Fair Value Gaps, and Support/Resistance levels are excluded, so live results could differ from backtest results. Also, The stop-loss ladder was simplified for testing, so live results could differ further from backtest results.

## 8. Recommendation
(pending backtest)

## 9. Implementation Plan
If the recommendation is "go," the next steps are:
1. Form a single-member LLC in North Carolina
2. Set up business accounts: business name, EIN, business email, business bank account, business brokerage account, and business trading platform account
3. Meet with a CPA to plan for quarterly estimated tax payments
4. Log trade results in a structured format to support future performance analysis (see Phase 2: SQL)

## 10. Assumptions and Constraints

**Assumptions**
- Costs assume a single-member LLC
- Backtest results reasonably reflect live trading
- An S Corp election may be worth revisiting once profits are consistently high

**Constraints**
- Trading only occurs between 9:30am and 3:00pm
- Max daily loss of $250
- 1 contract per trade, micros only (MES and MYM)
- Starting capital of $2,500