# Financial Manager — Requirements

*Stage 1 · Conceptual planning · Phase 2 answers, amended through Phase 5 completion (2026-12-11)*

The [Phase 1 goals and capabilities](GOALS_AND_CAPABILITIES.md) establish scope and MVP priority. **Initial** means the first release of the corresponding application module, not necessarily the first platform release. **Future** denotes subsequent capabilities.

## Deployment and development

| Area | Initial | Future or open |
| --- | --- | --- |
| Deployment | Local access on macOS. Begin development on existing Intel Macs for weeks/months; target dedicated Mac Studio Max (exact configuration deferred). | Hybrid local and cloud deployment. Cloud provider undecided. |
| Languages and structure | Python as the primary application language, SQL as the primary query language, R as a first-class statistical research and optimization language, type hints, modular Python packages | JavaScript/TypeScript, Jupyter, direct production invocation of R models |
| Development workflow | Git/GitHub, unit and integration tests, linting and formatting. VS Code is the preferred IDE. | Containers, CI/CD, infrastructure as code |
| Security | Detailed security requirements are deferred to Phase 6. | Phase 6 defines the security requirements. |

## Financial data

- **Initial.** Historical market data, benchmark and index data, and point-in-time history. Target 20 years of daily history where available and justified by provider coverage, data quality, licensing, and cost. Target coverage of major U.S. indices, including the Russell 2000, subject to those conditions; exact historical commercial membership is not mandatory. Refresh daily and on demand.
- **Initial core.** Historical security reference data, persistent identifiers, historical ticker mappings, listing/delisting records and essential corporate actions. Ownership-first dataset-specific licensed retention; Sharadar primary, EODHD on demand. Dynamic point-in-time configurable universe including small, mid and large caps; exact commercial index constituent coverage not mandatory.
- **Initial portfolio / early execution.** Manual brokerage imports acceptable initially; prioritize read-only Schwab API integration and qualified execution after minimal accounting and research. Fidelity/Vanguard manual initially.
- **Future.** Fundamentals, filings, macroeconomic data, expanded reference and event datasets, news and sentiment, and personal documents. Expanded datasets must not block initial release.

## Quantitative research and backtesting

| Area | Initial | Future |
| --- | --- | --- |
| Strategy definition and execution | Support project-owned Python/configuration strategies and qualified language-independent R-generated model parameters/signals/targets, hybrid vectorized and event-driven backtesting with replaceable engines, multiple securities, transaction costs and slippage. | Multi-strategy backtests, short selling, margin and leverage |
| Research and evaluation | Technical and custom indicators, statistical modeling and optimization in Python or R, walk-forward validation, experiment tracking and visualization. Defer indicator prioritization, the specific indicator inventory, caching, models, libraries, tracking framework, and engine selection to strategy R&D. | Machine learning |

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
| Workflows | Daily ingestion, backfills, data validation, updates for indicators selected during strategy R&D, portfolio valuation, tax calculations, and manually initiated automated stock screening | Scheduled backtests, scheduled stock screening, independently initiated agent screening, and scheduled report generation |
| Job controls | Idempotency, retries, checkpoints, execution history and logging, concurrency controls, missed-run recovery, market calendar awareness, monitoring dashboard | Automated resource management and failure notifications |

## Performance and scalability

- **Initial.** Vectorized computation, local multiprocessing and parallelism, incremental processing, and memory-efficient execution. Caching is deferred to strategy R&D. Support background jobs, progress monitoring, cancellation, resumable experiments, configurable worker counts, standardized benchmarks, and execution and resource logging.
- **Future.** GPU, distributed, remote and cloud execution, automated resource allocation and scaling, storage monitoring, and performance regression testing.

### Provisional benchmarks

Targets remain provisional until representative workloads, hardware, measurement methodology and acceptance criteria are defined.

| Operation | Provisional target |
| --- | --- |
| Dashboard load | Under 3 seconds |
| Typical analytical query | Under 2 seconds |
| Daily market data update and refresh of indicators selected during strategy R&D | Under 5 minutes |
| Portfolio valuation | Under 10 seconds |
| Vectorized backtest | Under 10 seconds |
| Event-driven backtest | Under 60 seconds |
| Parameter optimization | Asynchronous, with progress monitoring |
| Historical backfill | Resumable background job |

## Reliability, recovery, and maintainability

| Area | Initial | Future |
| --- | --- | --- |
| Financial correctness | Financial calculation unit tests, reference datasets and expected results | Automated data integrity testing, cross-engine backtesting validation, external financial result validation, numerical precision standards |
| Backup and restoration | Application-aware Restic encrypted local backups on independent physical storage, daily backups for irreplaceable data, event-sensitive financial backups at initial execution, restoration utilities/testing; Time Machine complementary | Off-site or cloud backups, historical dataset versioning, database schema migrations, disaster recovery documentation |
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

Database engines and providers selected in Phase 5: DuckDB, Parquet, SQLite initially/PostgreSQL when justified; Sharadar primary, EODHD on demand; self-hosted Prefect selected; cloud provider remains undecided. Detailed integration Stage 2. Q5.9 consolidated stack and provisional direct TCO approved; detailed engineering estimates deferred. See TECHNOLOGY_SELECTION.md.

## Phase 5 checkpoint amendments (2026-12-11)

Approved selections and rationale: TECHNOLOGY_SELECTION.md, Q5.1–4. These amend only the identified Phase 2 requirements.

- Early sequence: data → quantitative research → minimal portfolio accounting → Schwab read-only → local simulation/shadow → limited strategy-integrated live execution with explicit approvals → research feedback → broader platform. Full portfolio, tax and agent modules not prerequisites. Lightweight simulation initial execution; comprehensive paper trading future. Scope and controls in Q5.2.5; market/limit day orders, whole shares, regular session, long-only, manual initiation, individual/enumerated batch exact expiring single-use approvals and reconciliation. No standing authority, blind replay, numerical risk limits or real trade testing approved.
- Selected infrastructure: Mac Studio Max after Intel development; DuckDB and Parquet canonical analytical datasets, SQLite transactions, PostgreSQL when justified, controlled local multiprocessing/workload isolation, Restic local backup. Physical design, compatibility and tests pending.
- Research: hybrid Polars/pandas, NumPy/PyArrow/SciPy, conditional Numba; project-owned feature/metric definitions and backtest contracts; indicator prioritization, the specific indicator inventory, caching, model families, optimization algorithms, and specialized packages deferred to strategy R&D. R first-class research and optimization; prioritize reuse of existing R code. Posit Public Package Manager date-pinned CRAN snapshots. Exact tracking framework deliberately deferred, not tracking requirements. Research environment version metadata and snapshot baselines initial; comprehensive dependency lifecycle management remains future. Qualified portable model parameters/signals/targets may support initial execution; direct production R invocation future. Python financial core independent of R. Macro data infrastructure remains future unless amended.
- Exact monetary representation and deterministic accounting required; formal precision standards and comprehensive cross-engine validation future, detailed Stage 2 rounding/tolerances. Restore with execution disabled, invalidate old approvals, reconcile before explicit reactivation. No automatic financial replay.
- Q5.5.1–5 approved: self-hosted Prefect, shared financial calendar, project-owned job/resource/recovery contracts and integrated monitoring; existing ORCH requirements preserved. Q5.9 direct expenditure approved provisionally; detailed economic estimate deferred; no procurement authorized.

## Phase 5 completion amendments (2026-12-11)

- Q5.6: Streamlit, Typer, typed Python API, selective Pydantic, Pydantic Settings with YAML/JSON and credential abstraction, Plotly primary and native research graphics, native data exports and future Quarto, standard logging/structlog with lightweight monitoring. Exact versions/physical design conditional; no mandatory HTTP API or external observability stack. See TECHNOLOGY_SELECTION.md for approved technology boundaries.
- All detailed LLM/agent planning and agent-specific Phase 6 evaluation deferred until deterministic platform developed and validated (DEC-028). Existing conceptual agent requirements retained for later module; deterministic financial security, authorization, data integrity, recovery and testing remain in scope. Initial means first release of relevant module. No new future deterministic enhancements promoted to initial scope by this amendment.
