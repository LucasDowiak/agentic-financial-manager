# Financial Manager — Goals and Capabilities

*Stage 1 · Conceptual planning · Phase 1 answers, amended through Phase 5 completion (2026-12-11)*

## Purpose and measures of success

Financial Manager is a personal portfolio agent for a single user. Its purpose is to grow net worth by improving investment returns relative to the user's own track record and outperforming the S&P 500 over equivalent periods. It should help the user research trading strategies, manage holdings, and follow the rules of each strategy and the intended portfolio structure.

## Core capabilities

- Independently keep financial data stores up to date.
- Backtest user-defined strategies using daily historical data.
- Surface key portfolio and strategy metrics in a dashboard to support buy and sell decisions.
- Screen stocks using predefined quantitative rules, rankings and optimization, manually or on a deterministic schedule (M6); independently initiated agent screening remains future.
- Organize holdings by strategy across brokerage accounts. Preserve the option to consolidate at a broker with stronger API access.
- Support investment tax accounting. Extend coverage later to tax optimization and broader personal tax planning and preparation.
- Introduce a narrow deterministic research-to-execution path early: after data, research, minimal accounting, Schwab read-only integration, local simulation and shadow execution, support limited strategy-integrated live orders only after explicit human authorization. Connect actual results to research feedback; the agent is not a prerequisite.

Strategy optimization should be configurable by strategy. A configurable risk-management engine is a future capability.

## Investment scope

| Area | Initial | Future | Out of scope |
| --- | --- | --- | --- |
| Assets | U.S. equities, ETFs, cash | International equities, mutual funds, fixed income including U.S. Treasuries, options, futures, cryptocurrency | |
| Trading horizons and allocation | Swing trading, position trading, long-term investing | Strategic asset allocation | Intraday trading |
| Strategy development | User-defined strategies | Agent-assisted and autonomous strategy discovery | |
| Accounts | Individual taxable brokerage | Traditional IRA, Roth IRA, rollover IRA, 401(k) and other employer plans, comprehensive paper trading | Joint taxable brokerage, HSA, bank and cash-management accounts |

## MVP priorities

| Priority | Capabilities |
| --- | --- |
| First practical milestones | Qualified daily financial data, strategy research/actionable signals, minimal accounting, simulation/shadow, qualified narrow Schwab execution (M1–M4) |
| Tier 1 after early execution | Execution expansion and quantitative stock screening/optimization (M5–M6) |
| Tier 2 | Portfolio management, coordinated multi-strategy expansion, investment tax accounting (M7–M9) |
| Future | Market intelligence, agent orchestration, scenario modeling |

Phase 7 Q7.1.4 supersedes earlier relative priorities; see PLANS.md. Dependencies and mandatory qualification override priority ordering.

## Data and interaction

The project anticipates brokerage and third-party integrations, including Fidelity, Schwab, and Vanguard. Other intended inputs include public sources such as the SEC and Federal Reserve, third-party APIs, macroeconomic variables, and personal documents in Google Drive. Phase 2 specifies which data categories enter the initial build.

The desired interaction channels include dashboards, conversational interfaces, the command line, scheduled reports, and notifications. See [REQUIREMENTS.md](REQUIREMENTS.md) for the Phase 2 rollout.

## Phase 5 checkpoint amendment (2026-12-11)

Early limited programmatic trading and research feedback are approved (Q5.2.2/5); no agent prerequisite and no unapproved trades. Manual brokerage interactions acceptable initially; Schwab prioritized for synchronization and execution; Fidelity/Vanguard manual imports initially. Lightweight local simulation is initial execution, comprehensive paper trading future. US small, mid and large equities are all in scope. R is first-class for research and optimization, with reuse of existing econometric code; qualified R-generated artifacts may support execution. See TECHNOLOGY_SELECTION.md for details. Other Phase 1 scope and priorities preserved.

## Deterministic-first sequencing amendment (2026-12-11)

Complete and validate the deterministic platform before detailed LLM/agent planning resumes. Early narrow execution sequencing and human authorization remain unchanged; monitoring/security/recovery are developed progressively. Remaining deterministic modules are completed before the agent phase. Preserve eventual agent goals and prior conceptual requirements, but no LLM or agent dependency in the deterministic platform. See PHASE5_COMPLETION.md and DEC-028.
