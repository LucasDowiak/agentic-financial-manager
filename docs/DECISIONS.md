# Architectural decision register
2026-12-08, through Phase 4. Approved decisions summarized here; domain specifications contain full scope. Proposed implementation details and grouped IDs are not additional commitments. Preserve superseded rationale when amended.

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

Deferred: DATA_ARCHITECTURE.md §9 and ARCHITECTURE.md §9. Phase 5 technology, Phase 6 security/evaluation, Phase 7 roadmap, Stage 2 detailed implementation. No technology or purchase approved here.
