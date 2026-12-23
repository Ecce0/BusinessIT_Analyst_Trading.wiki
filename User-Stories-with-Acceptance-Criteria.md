## User Stories with Acceptance Criteria

**US-01 | Daily P&L** (FR-04)
As a Trader, I want to see my daily P&L after each closed trade, so that I know where I stand against my daily loss limit.
- Given a trade has closed, when I check the dashboard, then it shows the updated daily P&L within 1 minute
- Given no trades have been taken, when the session opens, then the daily P&L shows $0

**US-02 | Daily loss alert** (FR-05)
As a Trader, I want an alert when my daily losses reach $250, so that I stop trading and avoid revenge trading.
- Given my daily P&L is -$250 or lower, when a trade closes, then the dashboard shows a "Stop trading" alert
- Given the alert has fired, when I check the dashboard, then the alert stays visible for the rest of the day

**US-03 | Trade log** (FR-03)
As a Trader, I want every trade recorded in my trade log, so that I can review what's working and what isn't.
- Given a trade has closed, when I open the trade log, then it shows the date, direction, entry, exit, stop, and P&L
- Given the trading day has ended, when I review the log, then every trade from that day is listed

**US-04 | Drawdown flag** (FR-06)
As a Trader, I want to know when my account drawdown reaches $750, so that I pause trading and protect my starting capital.
- Given my drawdown reaches $750, when I open the trade log, then the drawdown is flagged as "Pause trading"
- Given trading is paused, when I review the log, then the pause date is recorded

**US-05 | Day-45 decision** (FR-07)
As a Business Owner, I want to see my paper trading results against the $2,000/month pace, so that I can make the go/no-go decision at day 45.
- Given 45 days of paper trading are complete, when I open the Tableau Public dashboard, then it shows total P&L against the $3,000 target
- Given the dashboard is open, when I review it, then it shows profit factor, max drawdown, and loss-limit compliance next to each objective

**US-06 | Backup trade exit** (NFR-03)
As a Trader, I want a backup way to close my trades, so that no positions are left open if a platform fails.
- Given TradingView or Tradovate has a technical issue, when I can't close a trade on the platform, then I can close it through Tradovate's mobile app or by calling the trade desk
- Given the trading day starts, when I begin my pre-market check, then the trade desk phone number is saved and easy to find

## Self Notes
As a [persona], I [want to], [so that] - https://www.atlassian.com/agile/project-management/user-stories

Acceptance criteria - https://agilealliance.org/glossary/given-when-then/:
The Given-When-Then formula is a template intended to guide the writing of [acceptance tests](https://agilealliance.org/glossary/acceptance/) for a [User Story](https://agilealliance.org/glossary/user-story-template/):

(Given) some context
(When) some action is carried out
(Then) a particular set of observable consequences should obtain
