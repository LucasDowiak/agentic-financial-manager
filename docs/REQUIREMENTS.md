# Financial Manager — Requirements

*Stage 1 · Conceptual planning · Phase 2 answers*

The [Phase 1 goals and capabilities](GOALS_AND_CAPABILITIES.md) establish scope and MVP priority. **Initial** means the first release of the corresponding application module, not necessarily the first platform release. **Future** denotes subsequent capabilities.

## Deployment and development

| Area | Initial | Future or open |
| --- | --- | --- |
| Deployment | Local access on macOS. An Apple Mac mini or Mac Pro is the intended local server. | Hybrid local and cloud deployment. Cloud provider undecided. |
| Languages and structure | Python as the primary application language, SQL as the primary query language, R for supplemental statistical research, type hints, modular Python packages | JavaScript/TypeScript, Jupyter, direct production invocation of R models |
| Development workflow | Git/GitHub, unit and integration tests, linting and formatting. VS Code is the preferred IDE. | Containers, CI/CD, infrastructure as code |
| Security | Detailed security requirements are deferred to Phase 6. | Phase 6 defines the security requirements. |

## Financial data

- **Initial.** Historical market data, benchmark and index data, and point-in-time history. Target 20 years of daily history where available and justified by provider coverage, data quality, licensing, and cost. Include coverage of major U.S. indices, including the Russell 2000, subject to those conditions. Refresh daily and on demand.
- **Future.** Fundamentals, filings, macroeconomic data, brokerage data, security reference data, events, news and sentiment, and personal documents.

## Quantitative research and backtesting

| Area | Initial | Future |
| --- | --- | --- |
| Strategy definition and execution | Support Python and configuration-based strategies, with both vectorized and event-driven backtesting. Support multiple securities, transaction costs, and slippage. | Multi-strategy backtests, short selling, margin and leverage |
| Research and evaluation | Technical and custom indicators, statistical modeling, parameter optimization, walk-forward validation, experiment tracking and visualization | Machine learning |

## Portfolio accounting and analysis

| Area | Initial | Future |
| --- | --- | --- |
| Accounting | Portfolio ledger, cash tracking, tax lots, valuation, corporate actions, reconciliation, and manual transaction entry | |
| Performance and risk | Time-weighted and money-weighted returns, benchmark comparisons, attribution by strategy and security, risk metrics, portfolio dashboard | |
| Portfolio structure | Target allocation, allocation drift, and manual strategy assignment | Automated strategy assignment, rebalancing, portfolio optimization and simulation |

## Interfaces and reporting

| Area | Initial | Future |
| --- | --- | --- |
| Interfaces | CLI, Python interface, Python-based web dashboard | Custom web, conversational, and mobile interfaces |
| Dashboard coverage | Data management, quantitative research, portfolio performance, stock screening, investment tax | Market intelligence |
| Analysis and export | Interactive charts, experiment comparisons, CSV and spreadsheet export | HTML and PDF export, scheduled reports, email notifications |

## Automation and job operation

| Area | Initial | Future |
| --- | --- | --- |
| Triggers | Manual, scheduled, and dependency-driven workflows using a lightweight local-first scheduler | Event-driven and agent-driven workflows |
| Workflows | Daily ingestion, backfills, data validation, indicator updates, portfolio valuation, tax calculations, and manually initiated automated stock screening | Scheduled backtests, scheduled stock screening, independently initiated agent screening, and scheduled report generation |
| Job controls | Idempotency, retries, checkpoints, execution history and logging, concurrency controls, missed-run recovery, market calendar awareness, monitoring dashboard | Automated resource management and failure notifications |

## Performance and scalability

- **Initial.** Vectorized computation, local multiprocessing and parallelism, incremental processing, caching, and memory-efficient execution. Support background jobs, progress monitoring, cancellation, resumable experiments, configurable worker counts, standardized benchmarks, and execution and resource logging.
- **Future.** GPU, distributed, remote and cloud execution, automated resource allocation and scaling, storage monitoring, and performance regression testing.

### Provisional benchmarks

| Operation | Provisional target |
| --- | --- |
| Dashboard load | Under 3 seconds |
| Typical analytical query | Under 2 seconds |
| Daily market data update and indicator refresh | Under 5 minutes |
| Portfolio valuation | Under 10 seconds |
| Vectorized backtest | Under 10 seconds |
| Event-driven backtest | Under 60 seconds |
| Parameter optimization | Asynchronous, with progress monitoring |
| Historical backfill | Resumable background job |

## Reliability, recovery, and maintainability

| Area | Initial | Future |
| --- | --- | --- |
| Financial correctness | Financial calculation unit tests, reference datasets and expected results | Automated data integrity testing, cross-engine backtesting validation, external financial result validation, numerical precision standards |
| Backup and restoration | Automated local backups, daily backups for irreplaceable data, database restoration utilities, backup restoration testing | Off-site or cloud backups, historical dataset versioning, database schema migrations, disaster recovery documentation |
| Failure handling and observability | Graceful degradation, data freshness and completeness indicators, structured error handling and logging, provider failure isolation, centralized error history, automated health checks, system health and data quality dashboards | Alternative data provider failover, automated service recovery, external monitoring and alerting |
| Documentation and configuration | Architectural decision records, module-level technical documentation, configuration validation | Dependency version locking |

## Budget and operating costs

| Item | Requirement |
| --- | --- |
| Build versus buy | Balance cost and capability. |
| Initial operating budget | $50–$100 per month |
| Long-term operating budget | No fixed cap. Evaluate costs case by case. |
| Dedicated local hardware | $2,000–$5,000 |
| Specialized historical data | Purchase depends on data quality and coverage. |
| Total cost of ownership | Evaluate over three years. |

Database engine, scheduler implementation, data providers, and cloud provider remain open for technical planning.
