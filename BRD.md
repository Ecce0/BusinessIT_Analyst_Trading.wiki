# Business Requirements Document (BRD)

## 1. Purpose
This document defines what the trading business must do to move from a hobby to a structured small business. It turns the findings from the Business Case, Stakeholder Analysis, and Current vs. Future State Analysis into clear, testable business requirements.

## 2. Scope
**In scope:** Requirements for the 45-day paper trading stage, the day-45 go/no-go checkpoint, and launching the business after a "go" decision.

**Out of scope:** System-level requirements (covered in Functional and Non-Functional Requirements), my current strategy, and legal or tax advice.

## 3. Related Documents
- [Business Case](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Business-Case)
- [Stakeholder Analysis](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Stakeholders)
- [Current State vs. Future State](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Current-State-vs.-Future-State-Analysis)
- [Business Rules (Backtest Rules)](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Business-Rules-(Backtest-Rules))
- [Process Maps](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Process-Maps)

## 4. Business Objectives
1. Net profit of $2,000 per month after costs, for 3 months in a row
2. Profit factor of at least 2.0
3. Maximum drawdown no larger than $750
4. Follow the $250 daily loss limit on 100% of trading days

## 5. Business Requirements
Priority uses MoSCoW: **Must** (required), **Should** (important), **Could** (nice to have), **Won't** (not now).

| ID | Requirement | Why | Priority |
|---|---|---|---|
| BR-01 | The business must stop trading for the day once losses reach $250 | Protects starting capital and limits revenge trading | Must |
| BR-02 | The business must log every trade | Shows missed opportunities and mistakes, and supports analysis to refine entries and exits | Must |
| BR-03 | The business must paper trade the same rules, unchanged, for 45 days before risking capital | Avoids losing money before the strategy is proven in real time | Must |
| BR-04 | The business must not trade its own capital before the day-45 checkpoint | Starting live immediately risks capital before the strategy is proven | Won't (until a "go") |
| BR-05 | The business must not launch unless paper trading meets the objectives at a $2,000/month pace | Adds confidence that the hobby can become a business | Must |
| BR-06 | The business must pause trading if drawdown reaches $750 | Prevents losing the starting capital | Must |
| BR-07 | The business must meet with a CPA before live trading | To understand how much to set aside each quarter | Must |
| BR-08 | The business must set aside a fixed percentage of profits each quarter for taxes | To remain tax compliant | Must |
| BR-09 | The business must form a single-member LLC after a "go" decision | To become self-employed and separate business from personal liability | Must (after "go") |
| BR-10 | The business must keep business and personal money in separate accounts | Clean records for taxes and the CPA | Must (after "go") |
| BR-11 | The business must file the NC annual report every April | Keeps the LLC in good standing | Must (after "go") |
| BR-12 | The business should evaluate an S Corp election once profits are consistently high | Possible tax benefits at higher profit levels | Could |

## 6. Traceability
Each requirement traces back to where the need came from.

| ID | Source | Related document |
|---|---|---|
| BR-01 | Objective 4; Risk: loss of starting capital | Business Case, Business Rules |
| BR-02 | Gap: no trade log | Current vs. Future State |
| BR-03 | Recommendation: conditional go | Business Case (Implementation Plan, Stage 1) |
| BR-04 | Risk: strategy unprofitable or break-even | Business Case |
| BR-05 | Objective 1; day-45 checkpoint | Business Case, Process Map 2 |
| BR-06 | Objective 3; Risk: loss of starting capital | Business Case |
| BR-07 | Risk: tax surprises; Stakeholder: CPA | Business Case, Stakeholder Analysis |
| BR-08 | Stakeholders: IRS, NC Dept of Revenue | Stakeholder Analysis |
| BR-09 | Gap: no business entity | Current vs. Future State |
| BR-10 | Gap: no business accounts | Current vs. Future State |
| BR-11 | Stakeholder: NC Secretary of State | Stakeholder Analysis |
| BR-12 | Assumption: S Corp revisited at higher profits | Business Case |

## 7. Assumptions and Constraints
See the [Business Case (Section 10)](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Business-Case#10-assumptions-and-constraints) and [Business Rules (Backtest Rules)](https://github.com/Ecce0/BusinessIT_Analyst_Trading/wiki/Backtest-Results).
- Costs assume a single-member LLC
- Backtest results reasonably reflect live trading
- 1 contract per trade, MES only, starting capital of $2,500
- Trading only between 9:30am and 3:00pm (no new entries after 2:30pm)

## 8. Approval
| Role | Name | Status |
|---|---|---|
| Business Owner | Erica Collier | Approved |