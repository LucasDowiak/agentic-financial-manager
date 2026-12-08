# Financial Manager — Goals and Capabilities

*Stage 1 · Conceptual planning · Phase 1 answers*

## Purpose and measures of success

Financial Manager is a personal portfolio agent for a single user. Its purpose is to grow net worth by improving investment returns relative to the user's own track record and outperforming the S&P 500 over equivalent periods. It should help the user research trading strategies, manage holdings, and follow the rules of each strategy and the intended portfolio structure.

## Core capabilities

- Independently keep financial data stores up to date.
- Backtest user-defined strategies using daily historical data.
- Surface key portfolio and strategy metrics in a dashboard to support buy and sell decisions.
- Screen stocks automatically against predefined strategy rules when manually initiated in the initial screening module; independently initiated agent screening is a future capability.
- Organize holdings by strategy across brokerage accounts. Preserve the option to consolidate at a broker with stronger API access.
- Support investment tax accounting. Extend coverage later to tax optimization and broader personal tax planning and preparation.
- Over time, propose trade opportunities and execute a trade only after the user explicitly approves it.

Strategy optimization should be configurable by strategy. A configurable risk-management engine is a future capability.

## Investment scope

| Area | Initial | Future | Out of scope |
| --- | --- | --- | --- |
| Assets | U.S. equities, ETFs, cash | International equities, mutual funds, fixed income including U.S. Treasuries, options, futures, cryptocurrency | |
| Trading horizons and allocation | Swing trading, position trading, long-term investing | Strategic asset allocation | Intraday trading |
| Strategy development | User-defined strategies | Agent-assisted and autonomous strategy discovery | |
| Accounts | Individual taxable brokerage | Traditional IRA, Roth IRA, rollover IRA, 401(k) and other employer plans, paper trading | Joint taxable brokerage, HSA, bank and cash-management accounts |

## MVP priorities

| Priority | Capabilities |
| --- | --- |
| High | Financial data infrastructure, quantitative research and backtesting |
| Medium | Portfolio management and performance dashboard |
| Low | Stock screening, investment tax accounting |
| Future | Market intelligence, agent orchestration, scenario modeling |

Screening and investment tax accounting are part of the initial scope and rank below the core data, research, and portfolio work.

## Data and interaction

The project anticipates brokerage and third-party integrations, including Fidelity, Schwab, and Vanguard. Other intended inputs include public sources such as the SEC and Federal Reserve, third-party APIs, macroeconomic variables, and personal documents in Google Drive. Phase 2 specifies which data categories enter the initial build.

The desired interaction channels include dashboards, conversational interfaces, the command line, scheduled reports, and notifications. See [REQUIREMENTS.md](REQUIREMENTS.md) for the Phase 2 rollout.
