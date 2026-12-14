# Phase 5 completion — deterministic-first checkpoint

Date: 2026-12-11. Baseline canonical main commit `b36799aa69995b905b23fcdeccc8bd68100a0726` (tree `74f6e3c5a30e4bd4357b3a9557193e75c4de9856`). This checkpoint becomes canonical after review, commit and push. User approved Q5.9 A and explicitly confirmed deferral of agent-specific Phase 6 planning. No purchase, subscription, implementation or live financial action authorized.

## Consolidated stack

| Area | Approved direction |
|---|---|
| Data | Ownership-first hybrid; Sharadar primary, EODHD on demand; licensed retention, conditional 20 years, dynamic point-in-time cap/rank/membership universe |
| Brokerage | Schwab focus, schwab-py conditional; manual Fidelity/Vanguard; lightweight local simulation, shadow and exact human-authorized narrow execution |
| Hardware | Existing Intel Macs first, dedicated Mac Studio Max target; exact configuration unselected |
| Architecture | Local-first modular monolith, Python/SQL, R first-class research and optimization |
| Persistence | DuckDB analytical, canonical DuckDB/Parquet per dataset, SQLite transactional, PostgreSQL only when justified |
| Compute | Polars/pandas/NumPy/PyArrow/SciPy; bounded multiprocessing, controlled writes; specialized packages strategy-driven |
| Research | Project-owned feature/metric definitions and hybrid replaceable backtesting; native Python/qualified portable R parameters/signals/targets; no direct production R invocation initially |
| Reproducibility | Posit date-pinned CRAN snapshots, versioned configs/data/code/runtime, selective snapshots; tracking framework deferred |
| Workflows | Self-hosted Prefect, shared financial calendar, project-owned jobs/resource/recovery contracts, Prefect UI and application operational monitoring |
| Backup | Application-consistent Restic on independent physical storage; Time Machine complementary |
| Interfaces | Streamlit, Typer, typed Python API, selective Pydantic; no mandatory HTTP API |
| Config/secrets | Pydantic Settings, YAML/JSON, protected policies, credential abstraction; Keychain/keyring preferred conditional |
| Visualization | Plotly primary, native Python/R research graphics, selective alternatives |
| Export/reporting | CSV/Parquet/JSON/YAML, Excel-compatible initial; XLSX conditional; Quarto preferred future |
| Observability | Python logging/structlog, JSON Lines, SQLite error registry, psutil candidate, Prefect logs, selective metric history |
| Agent | All detailed LLM/agent/knowledge technology and evaluation planning deferred |

## Approved sequencing and scope amendment

1. Financial data acquisition, canonical database/storage, quality and validation.
2. Quantitative research and user-defined strategy development/qualification (Python and R).
3. Minimal accounting, Schwab read-only, local simulation and live shadow, qualified limited manual-initiation human-authorized execution, research feedback. No full portfolio/tax/agent prerequisite. Actual orders are real; no automatic real order tests, no standing permission, no blind replay. Existing Q5.2.5 limits apply; numerical limits not yet approved.
4. Remaining deterministic modules: portfolio management, screening, investment tax accounting and other approved deterministic processes, with monitoring, recovery, security, and reliability integrated throughout. Previously approved future deterministic enhancements are not silently promoted to MVP; Phase 7 defines implementation milestones. If scope of the eventual agent entry gate is ambiguous, clarify it before agent planning resumes.
5. Complete deterministic platform development and validation. All required deterministic capabilities must work without LLMs or agent services.
6. Only then resume detailed LLM/agent planning, including Q5.7/8 and agent-specific Phase 6 work; evaluate actual use cases and current technologies. Preserve existing conceptual agent goals and safety requirements. No agent implementation milestone authorized.

Phase 6 now focuses solely on deterministic security/testing/evaluation; Phase 7 on deterministic roadmap and handoff. Stage 2 technical planning precedes Stage 3 implementation. Security/reliability are progressive, not a late-only activity. No previously approved financial authorization requirement is deferred. Initial means first release of the corresponding module. Agent-specific requirements labeled initial agent apply only when that later module is planned and implemented.

## Three-year direct expenditure (Q5.9 A)

Approved planning method: three years, $50–100/month operating budget, $2,000–5,000 hardware, personal time excluded from weighted direct cost. Historical planning prices are not fresh quotes. Assume 36 months continuous operations, no price inflation, tax, trading costs, investment capital, additional paid tools, or LLM fees; actual operating costs may differ. Existing ChatGPT/Codex subscription allocation is not established; include incremental costs if incurred. No new subscriptions authorized.

| Expense | Original Q5.9 scenario | Later confirmation scenario |
|---|---:|---:|
| Mac Studio Max | $3,500 | $3,700 |
| Independent backup storage | $300 | $400 |
| Sharadar annual ($499 × 3) | $1,497 | $1,497 |
| EODHD (one month/year at $19.99) | $59.97 | $59.97 |
| Electricity (40 W × 24 × 365 × 3 × $0.25/kWh) | $262.80 | $262.80 |
| Mandatory incremental software licenses, hosting, LLM | $0 assumed | $0 assumed |
| Capital subtotal | $3,800 | $4,100 |
| Operating subtotal | $1,819.77 | $1,819.77 |
| Three-year direct TCO | $5,619.77 | $5,919.77 |
| Average monthly operating cost | $50.55 | $50.55 |
| Monthly headroom at illustrative $75 | $24.45 | $24.45 |

The user approved the consolidated stack and provisional TCO, not a specific hardware purchase. The original Q5.9 baseline was $3,800 capital; the subsequent assistant confirmation reported adjusted calculator values ($4,100 capital), but the actual adjustment is not independently evidenced in the available conversation. Preserve both scenarios rather than assert a user-approved hardware price. Both meet the stated budget bounds; exact capital assumption to confirm before purchase. Sharadar monthly $69 × 36 = $2,484 versus annual $1,497, difference $987; monthly billing scenario operating subtotal $2,806.77, average $77.97/month, still within upper budget but above $75 illustrative midpoint. Verify actual provider rates/terms, tax, hardware, backup capacity, power, API access, incremental tooling and other costs before acquisition. $0 assumptions mean no mandatory incremental cash expense established, not a guarantee. Capital budget separate from recurring cash.

Economic TCO: historical option-level effort assumptions at $100/hr are subjective, overlap, and not an approved project duration/effort estimate. User approved deferral of detailed engineering estimates until roadmap and technical planning. Deduplicate via work breakdown in Phase 7/Stage 2. Do not treat illustrative 1,000-hour sensitivity as an estimate.

## Unresolved qualification and design gates

| Area | Next resolution |
|---|---|
| Provider rights, historical coverage, point-in-time semantics, corrections, benchmark accuracy | Phase 6 test design / provider qualification |
| Schwab official restricted specifications, entitlements, OAuth lifecycle, order reconciliation, simulator/shadow and actual trade safety | Phase 6 / Stage 2 / staged execution qualification |
| Intel/ARM runtime and dependencies, performance, exact versions, hardware configuration | Stage 2 / before acquisition |
| Physical schemas, monetary representation details, partitioning, publication atomicity/recovery, concurrency, process isolation | Stage 2, with Phase 6 criteria |
| Credential isolation, unattended Keychain behavior, secure Schwab tokens, restoration | Phase 6 / Stage 2 |
| Backtesting engines, indicators, caching, models, optimization, tracking framework | Actual strategy R&D |
| R package inventory and existing code integration | Strategy R&D; preserve first-class R |
| Native XLSX, Kaleido, specialized visualization, Quarto | Conditional or future module qualification |
| Numerical risk limits, resource thresholds, benchmark acceptance, retention, RPO/RTO | Phase 6/Stage 2, explicit approval as relevant |
| Agent-specific planning | After deterministic development and validation |

## Reconciliation notes

No change to Q5.1–4 approvals. Q5.5/6 choices recorded in TECHNOLOGY_SELECTION.md and DECISIONS.md, historical score vectors recomputed in TECHNOLOGY_EVALUATIONS.md. Earlier Phase 5 in-progress references superseded. Prior conceptual agent requirements are retained but not implementation prerequisites. No empirical performance/security/data/broker test conducted at this checkpoint; no current price revalidation. Review all changes before committing. Qualification families proposed in prior discussion are not binding test specs; Phase 6 should consolidate and avoid duplicate requirements.

## Later Phase 7 reconciliation (2026-12-13)
Historical cost scenarios and scores unchanged; PLANS.md records milestone-driven spending, independent Mac Studio acquisition and planned post-acquisition migration, and provisional effort ranges to refine in Stage 2. Tier 1 execution expansion and quantitative screening; Tier 2 portfolio, coordinated strategies, investment tax. Earlier stage/priority statements reflect Phase 5 history; current status PROJECT_STATUS.md. No price revalidation or procurement.
