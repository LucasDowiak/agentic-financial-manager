# Architectural decision register
2026-12-11, through Phase 5 completion (deterministic scope). Earlier decisions retained as historical rationale; explicit amendments below take precedence. Approved decisions summarized here; domain specifications contain full scope. Proposed implementation details and grouped IDs are not additional commitments. Preserve superseded rationale when amended.

| ID | Phase | Decision | Rationale / constraints |
|---|---|---|---|
| DEC-001 | 1 | Single-user financial platform, eventual semi-autonomous agent | Net worth growth, benchmark and personal historical comparison; human trade approval |
| DEC-002 | 1 | Initial US equities/ETFs/cash, taxable brokerage, swing/position/long-term, strategy segmentation | Focus scope; intraday excluded |
| DEC-003 | 1 | Data/quant high, portfolio medium, screening/tax low, agent/intelligence/scenarios future | Separate screening automation from independent task initiation |
| DEC-004 | 2/3 | Local-first/hybrid later, Python/SQL plus R research | Avoid unnecessary infrastructure, preserve statistical flexibility |
| DEC-005 | 2 | $50–100 monthly, $2–5k hardware, three-year TCO | Balance build/buy, later costs case-by-case |
| DEC-006 | 2 | Hybrid Python/config strategies, vectorized/event-driven backtesting | Research flexibility; engine not chosen |
| DEC-007 | 2 | Portfolio accounting, strategy-specific risk, investment tax accounting | Auditable records; portfolio-wide risk future |
| DEC-008 | 3 | Hybrid multi-provider acquisition/local licensed retention/offline research | No mandatory multiple subscriptions |
| DEC-009 | 3 | Dynamic point-in-time universe default, conditional 20 years | Avoid survivorship bias |
| DEC-010 | 3 | Layered raw/canonical/derived, effective dates and timestamps, reduced sufficient prices | Provenance and provider-dependent representation |
| DEC-011 | 3 | Hybrid analytical/transactional; DuckDB/Parquet/SQLite preferred | Final selection and cross-store atomicity open |
| DEC-012 | 3 | Standard incremental ingestion and dependency-aware transforms, configurable quality | Preserve missing/outliers, quarantine invalid |
| DEC-013 | 3 | Licensed history retention, protected deletion, metadata plus selective snapshots | Reproducibility without universal versioning |
| DEC-014 | 4 Q1 | Modular monolith, layered domains, multiple local processes, independent core | Avoid premature microservices and LLM dependency |
| DEC-015 | 4 Q2 | Shared calculations/domain services, deterministic authority, lightweight CQS, versioned strategies | Avoid duplicated logic, formal CQRS future |
| DEC-016 | 4 Q3 | Hybrid workflows/bounded plans, single logical agent, simplest sufficient pattern | Predictability/cost |
| DEC-017 | 4 Q3 | Provider-independent LLM, one hosted primary initially | Local/multi-model future |
| DEC-018 | 4 Q4–5 | Direct Python invocation via lightweight registered tools | Approved reconciliation; no mandatory network boundary, independent controls |
| DEC-019 | 4 Q4 | Granular/composite tools, MCP client first/server later, artifact refs, approved scripts | Minimize context and code risk |
| DEC-020 | 4 Q5 | DAG workflows/bounded plans, persistent local jobs, checkpoint recovery, configurable workers | Shared core infrastructure |
| DEC-021 | 4 Q6 | Local hybrid memory, structured-first/selective semantic, budget-aware context | Authoritative records prevail; provider-managed memory excluded |
| DEC-022 | 4 Q6 | Automatic operational memory, approval for authoritative preferences, controlled disclosure | Preserve user authority and ownership |
| DEC-023 | 4 Q7 | Hierarchical deny-by-default, bounded delegation, proactive future | No self-escalation |
| DEC-024 | 4 Q7 | Exact expiring individual/batch approvals, revalidation, single use | Block stale/duplicate orders; reconcile uncertain outcomes |
| DEC-025 | 4 Q7 | Strategy-specific risk first, fail-closed protected actions, independent intervention/kill switch | No automatic liquidation |
| DEC-026 | 4 Q8 | Single agent specialized profiles, explicit extensions, shared knowledge | Specialization without multiple runtimes |
| DEC-027 | 4 Q8 | Future hierarchical direction conditional on demonstrated benefits | Coordination deferred, no decentralized autonomous coordination, inherited restrictions/budgets |

Deferred: see DATA_ARCHITECTURE.md §9, ARCHITECTURE.md §9, and TECHNOLOGY_SELECTION.md for current selections, conditional candidates and open work. Phases 5 and 6 complete for deterministic scope; agent planning deferred. Phase 7 deterministic roadmap next, Stage 2 detailed technical planning. No purchase or implementation milestone authorized.

## Phase 5 checkpoint decisions (2026-12-11)

Earlier DEC-001–027 retained for history. Q identifiers stable for traceability. Full rationale, conditional choices and open qualification in TECHNOLOGY_SELECTION.md; provisional scoring in TECHNOLOGY_EVALUATIONS.md.

| ID | Approved decision / amendment |
|---|---|
| REC-001 | Phases 1–4 complete; remove outdated provisional sync language. |
| REC-002 | Historical reference and essential corporate actions initial; expanded reference/events must not block initial. |
| REC-003 | Manual brokerage initially; API synchronization fast follow by feasibility. Later Q5.2.2 specifies early Schwab execution sequence. |
| REC-004 | Database engines, schedulers and providers selected in Phase 5; physical integration Stage 2. |
| REC-005 | Performance targets provisional pending benchmark methodology. |
| REC-006 | Assess aggregate operating expenses and finalize capability/budget trade-offs Q5.9. |
| Q5.EVAL | Approved eight criteria/weights and raw/unweighted/weighted reporting. Amendment: weighted three-year direct financial expenditure only; separate opportunity cost. Unknown mandatory gates not passed. |
| Q5.1.1 | Ownership-first hybrid acquisition, continued licensed personal retention preferred (DEC-008). |
| Q5.1.2 | Dynamic configurable cap/rank/index universe, small/mid/large; exact index coverage not mandatory (DEC-009). |
| Q5.1.3 | Sharadar primary, EODHD on demand; qualification pending. |
| Q5.1.4 | Reduced sufficient canonical storage and selective materialization (DEC-010/012). |
| Q5.1.5 | Targeted initial provider qualification and progressive module validation. |
| Q5.2.1 | Hybrid brokerage, Schwab focus, manual Fidelity/Vanguard. |
| Q5.2.2 | Early narrow research-to-execution sequence; amends the earlier future execution sequencing in the Phase 4 architecture and handoff; supplements DEC-003 priorities. |
| Q5.2.3 | schwab-py adapter, conditional qualification. |
| Q5.2.4 | Lightweight local simulator initially; comprehensive paper trading future. |
| Q5.2.5 | Strategy-integrated manual-initiation execution, exact individual/batch approvals; preserves DEC-024/025. |
| Q5.3.1 | Mac Studio Max after transitional Intel development. |
| Q5.3.2 | DuckDB analytical engine. |
| Q5.3.3 | SQLite initially, PostgreSQL when justified. |
| Q5.3.4 | DuckDB and Parquet canonical analytical persistence, with authority defined per dataset (finalizes DEC-011 direction). |
| Q5.3.5 | Controlled local multiprocessing, workload isolation and resource budgets (DEC-020). |
| Q5.3.6 | Restic application-aware local backup; Time Machine complementary. |
| Q5.4.1 | Python-primary with registered R workflows (DEC-004). |
| Q5.4.2 | Hybrid Polars/pandas, NumPy/PyArrow/SciPy. |
| Q5.4.3 | Hybrid indicators and project-owned registry. Defer indicator prioritization, the specific indicator inventory, and caching to strategy R&D. |
| Q5.4.4 | Project-owned hybrid backtesting and replaceable engines; engine adoption deferred to strategy needs (DEC-006). |
| Q5.4.5 | Hybrid statistical/optimization; R first-class and preferred where appropriate, reuse existing code; package list non-exhaustive. |
| Q5.4.6 | Deliberately defer experiment tracking framework; Posit Public Package Manager snapshots selected. |
| Q5.4.7 | Hybrid analytics and project-owned metric definitions (DEC-015). |
| Q5.4.8 | Language-independent strategy integration; qualified R artifacts allowed initially, direct R invocation future; amends FIN-004/005. |

Earlier checkpoint ended before Q5.5.1; superseded by the completion decisions below. No purchases, implementation or financial transactions authorized.

## Phase 5 completion decisions (2026-12-11)

| ID | Approved decision / amendment |
|---|---|
| Q5.5.1 | B: Self-hosted Prefect with project-owned interfaces; operational state independent of financial authority (DEC-020, ORCH-001–006). |
| Q5.5.2 | B: Prefect scheduling and shared project-owned financial calendar; exchange_calendars preferred conditional candidate; calendar-aware missed/overlap policies. |
| Q5.5.3 | B: Hybrid Prefect execution plus project-owned job identity, resource admission, priorities and protected capacity. |
| Q5.5.4 | B: Prefect recovery plus project-owned durable checkpoints, domain eligibility and reconciliation-first protected recovery. |
| Q5.5.5 | B: Prefect technical monitoring and project-owned integrated operational dashboard/control interfaces. |
| Q5.6.1 | A: Streamlit local multipage dashboard; independent services, transient UI state, Prefect background work. |
| Q5.6.2 | B: Typed Python API, Typer, selective Pydantic; HTTP API remains future, FastAPI candidate. |
| Q5.6.3 | B: Pydantic Settings, versioned YAML/JSON, credential abstraction; Keychain/keyring preferred subject to security qualification; protected policy records. |
| Q5.6.4 | D: Hybrid visualization, Plotly primary; native Python/R research and project-owned chart conventions. |
| Q5.6.5 | C: Native exports; Quarto preferred future standardized report candidate; XLSX and static Plotly export conditional. |
| Q5.6.6 | B: Python logging + structlog, JSON Lines, lightweight local resource/health/error monitoring; financial audit independent. |
| Q5.7.1 | D: Provider-neutral evaluation-driven future selection, OpenAI qualification baseline; no actual model/provider procurement. |
| DEC-028 | Explicit deterministic-first sequencing amendment: defer Q5.7.2 onward, Q5.8 and all agent-specific Phase 6 planning until deterministic platform developed and validated. Retain conceptual agent requirements (DEC-016–019, 021–023, 026–027) for future module. Q5.7.2 hybrid SDK proposal unapproved. No agent dependency in deterministic milestones. Financial security, authorization and testing not deferred. |
| Q5.9 | A: Approve consolidated deterministic technology stack and provisional direct TCO; defer detailed engineering estimates. See PHASE5_COMPLETION.md for two capital scenarios, assumptions and qualification. No procurement authorization. |

Phase 5 complete under revised scope. Phase 6 deterministic security/testing/evaluation next; Phase 7 deterministic roadmap; Stage 2 technical planning then Stage 3 incremental implementation. All other approved requirements and earlier rationale retained. DEC-028 is a newly assigned traceability ID for the explicit user decision, not a new substantive requirement. No implementation, subscription, purchase or live financial action authorized.

## Phase 6 completion decisions (2026-12-11)

All 28 requirements decisions approved; EVALUATION.md is authoritative for the detailed requirements and boundaries. No empirical test or live transaction conducted. Q identifiers retained for traceability.

| ID | Approved choice | Rationale / constraint |
|---|---|---|
| Q6.1.1 | B — Application-enforced security | Lightweight application enforcement; no extensive isolation requirement. |
| Q6.1.2 | B — Capability-based boundaries | Explicit component access and protected financial interfaces; physical enforcement later. |
| Q6.1.3 | A — Baseline security initially | Initial speed; risk-based threat modeling when agent workflow design resumes. |
| Q6.2.1 | C — Hybrid authentication | Routine OS access plus sensitive-operation authentication; approval remains separate. |
| Q6.2.2 | B — Managed credential lifecycle | Secure storage, supported renewal, expiry/revocation and fail-closed brokerage. |
| Q6.2.3 | A — Uniform protection | Prioritize speed; exclude all PII/NPI from operational logs; separate protected audit. |
| Q6.3.1 | B — Configurable rule-based controls | Order, position, daily and strategy constraints; numeric limits deferred. |
| Q6.3.2 | B — Staged authorization | Persistent exact proposals, review, single use, revalidation and reconciliation. |
| Q6.3.3 | B — Manual and automatic suspension | Persistent manual/automatic suspension; explicit reconciled resumption. |
| Q6.4.1 | B — Targeted empirical qualification | Dataset/interval qualification, coverage/PIT/rights and independent samples. |
| Q6.4.2 | B — Severity-based enforcement | Quality checks, quarantine and downstream enforcement; remediation future. |
| Q6.4.3 | B — Selective version retention | Correction lineage and sufficient selected snapshots; comprehensive revisions future. |
| Q6.5.1 | B — Reference-based validation | Independent reference tests, invariants and edge cases. |
| Q6.5.2 | B — Lifecycle integrity testing | Atomicity, reconciliation, failure and recovery tests. |
| Q6.5.3 | B — Domain-specific precision standards | Lightweight initial domain conventions; comprehensive numerical assurance future. |
| Q6.6.1 | B — Reference and scenario-based validation | Known outcomes, bias, timing, fees, accounting and reproducibility. |
| Q6.6.2 | B — Structured statistical validation | Out-of-sample/walk-forward, sensitivity and diagnostics in Python/R. |
| Q6.6.3 | B — Artifact-based reproducibility | Code/data/environment lineage and on-demand reproduction; tracking framework deferred. |
| Q6.6.4 | B — Progressive execution qualification | Simulation/shadow, deployment approval, exact authorized live execution and feedback. |
| Q6.7.1 | A — Basic application testing | Unit/basic integration/manual interface tests; mandatory domain tests preserved. |
| Q6.7.2 | B — Targeted automated validation | Automated report/export accuracy; visual inspection manual. |
| Q6.8.1 | B — Scenario-based reliability testing | Targeted failure, retry, checkpoint, scheduling and idempotency tests. |
| Q6.8.2 | B — Targeted monitoring validation | Critical monitoring, audit completeness and sensitive-log exclusion. |
| Q6.9.1 | B — Application-aware recovery validation | Coordinated encrypted restoration, reconciliation and approval invalidation. |
| Q6.9.2 | B — Dataset-specific schedule | Dataset-specific cadence; exact RPO/RTO, retention and schedules deferred. |
| Q6.10.1 | A → B — Hardware-stage qualification | Basic Intel performance, workload benchmarks on Mac Studio; targets provisional. |
| Q6.10.2 | B — Risk-based test coverage | Mandatory risk-based domain tests; flexible general coverage; no arbitrary percentage. |
| Q6.10.3 | A — Basic milestone acceptance | Basic requirements/tests/manual review; mandatory existing qualification preserved. |

Reconciliation: Q6.5.3 supersedes earlier future-only precision standards with lightweight initial domain conventions; comprehensive numerical assurance future. Q6.4.2/Q6.5.2 confirm targeted automated data/integrity tests initial; comprehensive integrity automation future. Q6.2.3 excludes sensitive operational logging without discarding protected financial audit. Q6.1.3 defers formal risk-based threat modeling until agent workflows; Q6.10.2 risk-based test coverage remains initial. Q6.7.1 basic application testing and Q6.10.3 basic acceptance do not waive earlier mandatory financial/data/security/recovery qualification. Q6.10.1 hardware-staged performance methodology reconciles REC-005; targets still provisional. DEC-028 and all prior agent conceptual requirements/technology deferrals preserved. No new technology selections or acquisition approval. Phase 7 deterministic roadmap next; Stage 2 and implementation require later approval.

## Phase 7 completion (2026-12-13)
All 37 questions resolved in PHASE7_DECISIONS.md (authoritative Phase 7 decision register), roadmap in PLANS.md. Q7.1.4 supersedes DEC-003 relative priorities; Q7.6.2 advances scheduled deterministic screening; Q7.6.4 approves coordinated independent strategies (not combined multi-strategy backtests); Q7.8.1 final revision supersedes fixed migration timing; Q7.9.2 adds human acceptance/progression to basic acceptance; Q7.10 delegates routine technical decisions within approved boundaries. No change to DEC-028 or Phase 6 qualification. Stage 2 approval pending; no implementation/procurement/live activity authorized. Historical checkpoint statements above are preserved as historical, not current status.
