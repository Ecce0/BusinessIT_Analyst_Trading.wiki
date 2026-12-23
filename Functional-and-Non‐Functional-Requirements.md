## Functional Requirements
| ID | Requirement | Traces to | Priority |
|---|---|---|---|
| FR-01 | TradingView must send entry and exit orders to Tradovate | BR-03 | Must |
| FR-02 | Tradovate must record every fill and the P&L for each trade | BR-02 | Must |
| FR-03 | The trade log (Excel) must store each trade's date, direction, entry, exit, stop, P&L, and whether the rules were followed | BR-02 | Must |
| FR-04 | The TradingView dashboard must show daily P&L after each closed trade | BR-01 | Must |
| FR-05 | The dashboard must alert me when daily losses reach $250 | BR-01 | Must |
| FR-06 | The trade log must track running drawdown and flag when it reaches $750 | BR-06 | Must |
| FR-07 | Tableau Public must show weekly P&L against the $2,000/month pace (about $3,000 by day 45) | BR-05 | Should |
| FR-08 | The journal must record weekly lessons, missed opportunities, and rule breaks | BR-02, BR-03 | Should |
| FR-09 | The trade log must total net profit by quarter to support tax set-asides | BR-07, BR-08 | Should |

## Non-Functional Requirements
| ID | Category | Requirement | Traces to | Priority |
|---|---|---|---|---|
| NFR-01 | Performance | The dashboard must update within 1 minute of a trade closing, with minimal lag | BR-01 | Must |
| NFR-02 | Reliability | TradingView and Tradovate must be kept up to date, and the connection checked before each session | BR-01, BR-03 | Must |
| NFR-03 | Availability | A backup way to close open positions must always be available (Tradovate's web or mobile app, and the trade desk phone number saved) | BR-01, BR-06 | Must |
| NFR-04 | Security | Tradovate and TradingView accounts must use multi-factor authentication | BR-06 | Must |
| NFR-05 | Security | Accounts should be protected with a hardware security key (YubiKey) | BR-06 | Should |
| NFR-06 | Usability | The dashboard must show daily P&L, drawdown, and the loss limit status on one screen, readable at a glance | BR-01, BR-06 | Should |
| NFR-07 | Data retention | Trade records must be kept for as long as the CPA advises for tax purposes | BR-07, BR-08 | Must |