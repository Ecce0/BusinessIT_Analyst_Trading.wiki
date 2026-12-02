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

**Option 1: Keep trading as a hobby**
Continue trading as I do now, without a formal business structure.
- **Pro:** Low cost and low pressure, with no business setup or ongoing business expenses.
- **Con:** Requires being at my laptop for the entire trading session, which takes significant time and mental energy without producing reliable income.

**Option 2: Trade my own capital as a business**
Fund a business trading account with my own capital and trade the strategy live.
- **Pro:** I keep 100% of the profits and stay in full control. Having real capital at stake also reinforces discipline with my risk management rules.
- **Con:** Requires a minimum of $2,500 in starting capital. Without proof that the strategy is profitable, this is a significant financial risk, with no guarantee of profit or even breaking even.

**Option 3: Phased launch**
Paper trade the strategy in TradingView for 45 days. If it meets the business objectives, switch to my own capital for the next 45 days.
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

### Estimated Costs (ALL TBD)
- Yearly expected costs of business (LLC, Sole Prop, S-Corp)
- Cost to discuss with tax accountant to determine how much has to go into paying taxes for trading
- Cost of subscriptions to platforms - Tradingview, Tradovate, and possibly to pay for indicators; all 3 being annually payments
- Commission is unknown during the month, but I can determine the average amount based on backtesting
- Cost to cover losses to keep account a minimum margin to trade Micros (MES and MYM); losses aren't expected due to strict risk management, but just in case, will maintain specific amount as buffer. 

### Expected Benefits
**Financial:** Expected net profit after costs. [pending backtest]
**Non-financial:** [e.g., structure, discipline, progress toward self-employment.]

### Return on Investment (ROI)
[pending backtest]

## 7. Risks and Mitigation
| Risk | Impact | Mitigation |
|------|--------|------------|
| [Market Volatility] | The daily sentiment of the market can change volatility depending on current events | Review Bloomberg news, FOMC Meeting dates to avoid trading for the day |
| [Business risk 2] | | |
| [Business risk 3] | | |

**Analysis limitation:** The backtest covers only the EMA rules. Supertrend, Fair Value Gaps, and Support/Resistance levels are excluded, so live results could differ from backtest results.

## 8. Recommendation
[pending backtest]

## 9. Implementation Plan
If the recommendation is "go," the next steps are:
1. Choose a business structure (LLC, sole proprietorship, or S-Corp) by researching North Carolina requirements and the best fit for a one-person trading business
2. Set up business accounts - initiating the business and business name, obtaining EIN, email address, business bank account (for deposits), business brokerage account, business account with trading platform.
3. Trade results will be logged in a structured format to support future performance analysis (see Phase 2: SQL)

## 10. Assumptions and Constraints
- Backtest results reasonably reflect live trading
- Trading only occurs between 0930 - 1500
- There is a max daily loss of $250
- 1 Contract per trade, using micros only, starting capital of $2500
