# Phase 5 technology evaluation ledger

Checkpoint 2026-12-11. Companion to TECHNOLOGY_SELECTION.md; scores are historical provisional judgments, not approval or measured performance. Recomputed from available criterion vectors. Criterion order: capability, direct TCO, data/reproducibility, integration, reliability, portability, performance, simplicity; weights 25/20/15/10/10/10/5/5. Raw sum /40; unweighted raw × 2.5; weighted dot product /5. All scores 0–5. Direct-cost amendment: personal labor excluded from weighted TCO, report economic cost separately. Local free alternatives with no demonstrated incremental cash difference provisionally equal 5. Hardware and subscription differences remain direct costs; do not infer verified prices. An unqualified mandatory gate overrides any score. Scores do not reopen approvals.

## Q5.1.3 Data providers

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Sharadar | 5, 4, 4, 5, 4, 4, 4, 5 | 5, 4, 4, 5, 4, 4, 4, 5 | 35 | 87.5 | 88 | 88 |
| EODHD historical | 2, 5, 3, 4, 4, 5, 4, 4 | 2, 5, 3, 4, 4, 5, 4, 4 | 31 | 77.5 | 73 | 73 |
| EODHD combined | 3, 3, 3, 3, 4, 5, 4, 3 | 3, 3, 3, 3, 4, 5, 4, 3 | 28 | 70 | 67 | 67 |

## Q5.2.3 Schwab adapter

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Direct REST | 5, 3, 5, 2, 3, 5, 5, 3 | 5, 5, 5, 2, 3, 5, 5, 3 | 33 | 82.5 | 88 | 80 |
| schwab-py | 5, 5, 4, 5, 4, 4, 4, 4 | 5, 5, 4, 5, 4, 4, 4, 4 | 35 | 87.5 | 91 | 91 |
| Schwabdev | 4, 5, 4, 5, 3, 4, 4, 4 | 4, 5, 4, 5, 3, 4, 4, 4 | 33 | 82.5 | 84 | 84 |

Original order: schwab-py, Schwabdev, Direct REST. Revised order (ties possible): schwab-py, Direct REST, Schwabdev. Existing approval unchanged.

## Q5.2.4 Local simulator

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Mock only | 2, 5, 3, 5, 4, 5, 5, 5 | 2, 5, 3, 5, 4, 5, 5, 5 | 34 | 85 | 77 | 77 |
| Lightweight | 5, 4, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 91 |
| Comprehensive | 5, 2, 4, 1, 2, 5, 3, 2 | 5, 5, 4, 1, 2, 5, 3, 2 | 27 | 67.5 | 78 | 66 |
| External | 3, 3, 3, 3, 3, 2, 4, 2 | 3, 3, 3, 3, 3, 2, 4, 2 | 23 | 57.5 | 58 | 58 |

Original order: Lightweight, Mock only, Comprehensive, External. Revised order (ties possible): Lightweight, Comprehensive, Mock only, External. Existing approval unchanged. External simulator cost not established; original score retained as unverified scenario rather than equated to free local alternatives.

## Q5.2.5 Execution scope

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Minimal | 2, 5, 2, 5, 4, 4, 4, 5 | 2, 5, 2, 5, 4, 4, 4, 5 | 31 | 77.5 | 71 | 71 |
| Integrated | 5, 4, 5, 4, 4, 5, 4, 4 | 5, 5, 5, 4, 4, 5, 4, 4 | 36 | 90 | 94 | 90 |
| Automated | 5, 3, 5, 3, 3, 5, 4, 3 | 5, 5, 5, 3, 3, 5, 4, 3 | 33 | 82.5 | 89 | 81 |
| Comprehensive | 5, 1, 4, 1, 2, 4, 4, 1 | 5, 5, 4, 1, 2, 4, 4, 1 | 26 | 65 | 76 | 60 |

Original order: Integrated, Automated, Minimal, Comprehensive. Revised order (ties possible): Integrated, Automated, Comprehensive, Minimal. Existing approval unchanged.

## Q5.3.1 Hardware

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Existing Intel | 2, 5, 4, 3, 2, 4, 2, 4 | 2, 5, 4, 3, 2, 4, 2, 4 | 26 | 65 | 66 | 66 |
| Mac mini Pro | 5, 5, 5, 5, 4, 4, 4, 5 | 5, 5, 5, 5, 4, 4, 4, 5 | 37 | 92.5 | 95 | 95 |
| Mac Studio Max | 5, 3, 5, 5, 4, 4, 5, 5 | 5, 3, 5, 5, 4, 4, 5, 5 | 36 | 90 | 88 | 88 |
| Hybrid/cloud | 5, 3, 4, 2, 3, 5, 5, 2 | 5, 3, 4, 2, 3, 5, 5, 2 | 29 | 72.5 | 76 | 76 |

## Q5.3.2 Analytical DB

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| DuckDB | 5, 5, 5, 5, 4, 5, 4, 5 | 5, 5, 5, 5, 4, 5, 4, 5 | 38 | 95 | 97 | 97 |
| ClickHouse | 5, 4, 4, 3, 4, 4, 5, 2 | 5, 5, 4, 3, 4, 4, 5, 2 | 32 | 80 | 86 | 82 |
| PostgreSQL | 4, 4, 5, 3, 5, 4, 3, 3 | 4, 5, 5, 3, 5, 4, 3, 3 | 32 | 80 | 85 | 81 |
| Polars | 3, 5, 4, 4, 4, 5, 5, 4 | 3, 5, 4, 4, 4, 5, 5, 4 | 34 | 85 | 82 | 82 |

Original order: DuckDB, ClickHouse, Polars, PostgreSQL. Revised order (ties possible): DuckDB, ClickHouse, PostgreSQL, Polars. Existing approval unchanged.

## Q5.3.3 Transactional DB

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| SQLite | 5, 5, 4, 5, 5, 4, 4, 5 | 5, 5, 4, 5, 5, 4, 4, 5 | 37 | 92.5 | 94 | 94 |
| PostgreSQL | 5, 5, 5, 3, 5, 5, 5, 3 | 5, 5, 5, 3, 5, 5, 5, 3 | 36 | 90 | 94 | 94 |
| DuckDB | 3, 5, 4, 4, 3, 4, 3, 4 | 3, 5, 4, 4, 3, 4, 3, 4 | 30 | 75 | 76 | 76 |

## Q5.3.4 Persistence

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| DuckDB-first | 4, 5, 4, 5, 4, 3, 5, 5 | 4, 5, 4, 5, 4, 3, 5, 5 | 35 | 87.5 | 86 | 86 |
| Parquet-first | 4, 5, 4, 4, 4, 5, 4, 4 | 4, 5, 4, 4, 4, 5, 4, 4 | 34 | 85 | 86 | 86 |
| Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| Table format | 5, 5, 5, 2, 3, 4, 5, 2 | 5, 5, 5, 2, 3, 4, 5, 2 | 31 | 77.5 | 85 | 85 |

## Q5.3.5 Concurrency

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Sequential | 2, 5, 5, 5, 5, 5, 2, 5 | 2, 5, 5, 5, 5, 5, 2, 5 | 34 | 85 | 82 | 82 |
| Controlled | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| Distributed | 5, 5, 4, 3, 3, 4, 5, 2 | 5, 5, 4, 3, 3, 4, 5, 2 | 31 | 77.5 | 84 | 84 |
| Containers | 4, 5, 5, 2, 4, 4, 4, 2 | 4, 5, 5, 2, 4, 4, 4, 2 | 30 | 75 | 81 | 81 |

## Q5.3.6 Backup

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Time Machine | 2, 5, 3, 5, 4, 2, 4, 5 | 2, 5, 3, 5, 4, 2, 4, 5 | 30 | 75 | 70 | 70 |
| Restic | 5, 5, 5, 4, 5, 5, 4, 4 | 5, 5, 5, 4, 5, 5, 4, 4 | 37 | 92.5 | 96 | 96 |
| Borg | 5, 5, 5, 4, 5, 4, 4, 4 | 5, 5, 5, 4, 5, 4, 4, 4 | 36 | 90 | 94 | 94 |
| Custom | 4, 5, 4, 2, 2, 5, 3, 2 | 4, 5, 4, 2, 2, 5, 3, 2 | 27 | 67.5 | 75 | 75 |
| Local+cloud | 5, 4, 5, 3, 5, 4, 5, 3 | 5, 4, 5, 3, 5, 4, 5, 3 | 34 | 85 | 88 | 88 |

## Q5.4.1 Languages

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Independent | 4, 5, 3, 5, 4, 5, 4, 5 | 4, 5, 3, 5, 4, 5, 4, 5 | 35 | 87.5 | 86 | 86 |
| Registered R | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| Direct bridge | 5, 5, 4, 3, 3, 4, 4, 3 | 5, 5, 4, 3, 3, 4, 4, 3 | 31 | 77.5 | 84 | 84 |
| Python only | 3, 5, 5, 5, 5, 5, 5, 5 | 3, 5, 5, 5, 5, 5, 5, 5 | 38 | 95 | 90 | 90 |

## Q5.4.2 Computation

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| pandas | 5, 5, 4, 5, 5, 4, 3, 5 | 5, 5, 4, 5, 5, 4, 3, 5 | 36 | 90 | 93 | 93 |
| Polars | 4, 5, 5, 4, 4, 5, 5, 4 | 4, 5, 5, 4, 4, 5, 5, 4 | 36 | 90 | 90 | 90 |
| Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| DuckDB | 4, 5, 5, 4, 4, 5, 4, 5 | 4, 5, 5, 4, 4, 5, 4, 5 | 36 | 90 | 90 | 90 |

## Q5.4.3 Features

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Native | 4, 5, 5, 3, 4, 5, 4, 4 | 4, 5, 5, 3, 4, 5, 4, 4 | 34 | 85 | 87 | 87 |
| Library-first | 4, 5, 3, 5, 4, 4, 4, 5 | 4, 5, 3, 5, 4, 4, 4, 5 | 34 | 85 | 84 | 84 |
| Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| Feature store | 4, 5, 4, 2, 3, 4, 4, 2 | 4, 5, 4, 2, 3, 4, 4, 2 | 28 | 70 | 76 | 76 |

## Q5.4.4 Backtesting

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Custom | 5, 5, 4, 2, 3, 5, 4, 3 | 5, 5, 4, 2, 3, 5, 4, 3 | 31 | 77.5 | 84 | 84 |
| VectorBT | 4, 5, 4, 4, 4, 3, 5, 4 | 4, 5, 4, 4, 4, 3, 5, 4 | 33 | 82.5 | 83 | 83 |
| Backtrader | 4, 5, 4, 4, 3, 3, 3, 4 | 4, 5, 4, 4, 3, 3, 3, 4 | 30 | 75 | 79 | 79 |
| Platform | 5, 5, 4, 2, 4, 3, 5, 2 | 5, 5, 4, 2, 4, 3, 5, 2 | 30 | 75 | 82 | 82 |
| Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |

## Q5.4.5 Stats/optimization

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Native | 4, 5, 4, 5, 4, 5, 3, 5 | 4, 5, 4, 5, 4, 5, 3, 5 | 35 | 87.5 | 88 | 88 |
| Optuna | 5, 5, 4, 4, 4, 4, 5, 4 | 5, 5, 4, 4, 4, 4, 5, 4 | 35 | 87.5 | 90 | 90 |
| Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| ML platform | 5, 5, 4, 2, 3, 4, 5, 2 | 5, 5, 4, 2, 3, 4, 5, 2 | 30 | 75 | 82 | 82 |

## Q5.4.6 Tracking (deferred)

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Custom | 4, 5, 5, 2, 3, 5, 4, 4 | 4, 5, 5, 2, 3, 5, 4, 4 | 32 | 80 | 83 | 83 |
| MLflow | 4, 5, 4, 4, 4, 4, 5, 3 | 4, 5, 4, 4, 4, 4, 5, 3 | 33 | 82.5 | 84 | 84 |
| Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 95 |
| DVC | 4, 5, 5, 3, 4, 5, 4, 3 | 4, 5, 5, 3, 4, 5, 4, 3 | 33 | 82.5 | 86 | 86 |
| Managed | 4, 3, 4, 4, 4, 2, 5, 4 | 4, 3, 4, 4, 4, 2, 5, 4 | 30 | 75 | 73 | 73 |

## Q5.4.7 Metrics

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Native | 4, 5, 5, 3, 4, 5, 4, 4 | 4, 5, 5, 3, 4, 5, 4, 4 | 34 | 85 | 87 | 87 |
| R-centric | 4, 5, 4, 4, 4, 4, 4, 3 | 4, 5, 4, 4, 4, 4, 4, 3 | 32 | 80 | 83 | 83 |
| Hybrid | 5, 5, 5, 4, 4, 5, 4, 4 | 5, 5, 5, 4, 4, 5, 4, 4 | 36 | 90 | 94 | 94 |
| Platform | 5, 5, 4, 2, 3, 3, 4, 2 | 5, 5, 4, 2, 3, 3, 4, 2 | 28 | 70 | 79 | 79 |

## Q5.4.8 Integration

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Python-only | 3, 5, 4, 3, 5, 4, 5, 5 | 3, 5, 4, 3, 5, 4, 5, 5 | 34 | 85 | 81 | 81 |
| Parameters | 4, 5, 5, 4, 5, 5, 5, 5 | 4, 5, 5, 4, 5, 5, 5, 5 | 38 | 95 | 93 | 93 |
| Hybrid | 5, 5, 5, 4, 4, 5, 4, 4 | 5, 5, 5, 4, 4, 5, 4, 4 | 36 | 90 | 94 | 94 |
| Direct R | 5, 5, 4, 3, 3, 4, 4, 2 | 5, 5, 4, 3, 3, 4, 4, 2 | 30 | 75 | 83 | 83 |

## Q5.5.1 Orchestration (unanswered)

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Custom | 4, 5, 4, 2, 3, 5, 4, 4 | 4, 5, 4, 2, 3, 5, 4, 4 | 31 | 77.5 | 80 | 80 |
| Prefect | 5, 5, 5, 5, 4, 4, 4, 4 | 5, 5, 5, 5, 4, 4, 4, 4 | 36 | 90 | 94 | 94 |
| Dagster | 5, 5, 5, 3, 4, 4, 4, 3 | 5, 5, 5, 3, 4, 4, 4, 3 | 33 | 82.5 | 89 | 89 |
| Luigi | 3, 5, 4, 4, 4, 4, 3, 4 | 3, 5, 4, 4, 4, 4, 3, 4 | 31 | 77.5 | 78 | 78 |
| Airflow | 5, 5, 5, 2, 4, 4, 5, 1 | 5, 5, 5, 2, 4, 4, 5, 1 | 31 | 77.5 | 86 | 86 |

## Limits and economic TCO

Earlier score vectors for Q5.1.1/2/4/5 and Q5.2.1/2 were not recoverable in the available checkpoint context; do not invent them. These decisions remain approved. Q5.1.3 and hardware scores retain historical direct price-related estimates pending final verified cash model. Q5.3.6 cloud and Q5.4.6 managed tracker cost scores are hypothetical paid scenarios, not verified pricing. Q5.5.1 is a proposal only; Airflow deployment gates conflict with native macOS/SQLite. Rankings do not establish empirical qualification.

Historical illustrative engineering estimates (hours, initial + 3 × annual maintenance; opportunity cost $100/hour, not a cash commitment). Scope varies, overlap possible; do not sum into a project estimate without de-duplication.

| Area | Candidate | Initial h | Annual h | 3-year h | Economic cost |
|---|---|---:|---:|---:|---:|
| Broker adapter | Direct | 70 | 20 | 130 | $13,000 |
| Broker adapter | schwab-py | 25 | 10 | 55 | $5,500 |
| Broker adapter | Schwabdev | 30 | 12 | 66 | $6,600 |
| Simulator | Mock | 20 | 5 | 35 | $3,500 |
| Simulator | Lightweight | 60 | 12 | 96 | $9,600 |
| Simulator | Comprehensive | 200 | 35 | 305 | $30,500 |
| Simulator | External | 50 | 15 | 95 | $9,500 |
| Execution | Minimal | 40 | 10 | 70 | $7,000 |
| Execution | Integrated | 100 | 20 | 160 | $16,000 |
| Execution | Automated | 180 | 35 | 285 | $28,500 |
| Execution | Comprehensive | 400 | 70 | 610 | $61,000 |
| Analytical DB | DuckDB | 30 | 8 | 54 | $5,400 |
| Analytical DB | ClickHouse | 65 | 20 | 125 | $12,500 |
| Analytical DB | PostgreSQL | 50 | 15 | 95 | $9,500 |
| Analytical DB | Polars | 45 | 12 | 81 | $8,100 |
| Transactional DB | SQLite | 35 | 8 | 59 | $5,900 |
| Transactional DB | PostgreSQL | 45 | 15 | 90 | $9,000 |
| Transactional DB | DuckDB | 50 | 12 | 86 | $8,600 |
| Persistence | DuckDB-first | 25 | 8 | 49 | $4,900 |
| Persistence | Parquet-first | 35 | 10 | 65 | $6,500 |
| Persistence | Hybrid | 45 | 12 | 81 | $8,100 |
| Persistence | Table format | 80 | 20 | 140 | $14,000 |
| Concurrency | Sequential | 15 | 5 | 30 | $3,000 |
| Concurrency | Controlled | 50 | 12 | 86 | $8,600 |
| Concurrency | Distributed | 70 | 20 | 130 | $13,000 |
| Concurrency | Containers | 80 | 20 | 140 | $14,000 |
| Backup | Time Machine | 5 | 2 | 11 | $1,100 |
| Backup | Restic | 25 | 5 | 40 | $4,000 |
| Backup | Borg | 30 | 6 | 48 | $4,800 |
| Backup | Custom | 65 | 15 | 110 | $11,000 |
| Backup | Cloud | 45 | 10 | 75 | $7,500 |
| Languages | Independent | 10 | 5 | 25 | $2,500 |
| Languages | Registered R | 30 | 8 | 54 | $5,400 |
| Languages | Bridge | 50 | 15 | 95 | $9,500 |
| Languages | Python-only | 5 | 2 | 11 | $1,100 |
| Compute | pandas | 15 | 5 | 30 | $3,000 |
| Compute | Polars | 25 | 8 | 49 | $4,900 |
| Compute | Hybrid | 30 | 10 | 60 | $6,000 |
| Compute | DuckDB | 20 | 7 | 41 | $4,100 |
| Features | Native | 60 | 15 | 105 | $10,500 |
| Features | Library-first | 25 | 8 | 49 | $4,900 |
| Features | Hybrid | 45 | 10 | 75 | $7,500 |
| Features | Feature store | 80 | 20 | 140 | $14,000 |
| Backtesting | Custom | 160 | 30 | 250 | $25,000 |
| Backtesting | VectorBT | 65 | 15 | 110 | $11,000 |
| Backtesting | Backtrader | 75 | 18 | 129 | $12,900 |
| Backtesting | Platform | 120 | 25 | 195 | $19,500 |
| Backtesting | Hybrid | 90 | 20 | 150 | $15,000 |
| Stats | Native | 30 | 8 | 54 | $5,400 |
| Stats | Optuna | 35 | 10 | 65 | $6,500 |
| Stats | Hybrid | 45 | 12 | 81 | $8,100 |
| Stats | ML platform | 100 | 25 | 175 | $17,500 |
| Tracking | Custom | 80 | 15 | 125 | $12,500 |
| Tracking | MLflow | 35 | 10 | 65 | $6,500 |
| Tracking | Hybrid | 45 | 10 | 75 | $7,500 |
| Tracking | DVC | 50 | 12 | 86 | $8,600 |
| Tracking | Managed | 30 | 8 | 54 | $5,400 |
| Metrics | Native | 65 | 15 | 110 | $11,000 |
| Metrics | R-centric | 35 | 8 | 59 | $5,900 |
| Metrics | Hybrid | 45 | 10 | 75 | $7,500 |
| Metrics | Platform | 90 | 20 | 150 | $15,000 |
| R-to-execution | Python | 25 | 8 | 49 | $4,900 |
| R-to-execution | Parameters | 30 | 8 | 54 | $5,400 |
| R-to-execution | Hybrid | 45 | 12 | 81 | $8,100 |
| R-to-execution | Direct R | 65 | 15 | 110 | $11,000 |
| Orchestration | Custom | 100 | 25 | 175 | $17,500 |
| Orchestration | Prefect | 45 | 10 | 75 | $7,500 |
| Orchestration | Dagster | 65 | 15 | 110 | $11,000 |
| Orchestration | Luigi | 60 | 15 | 105 | $10,500 |
| Orchestration | Airflow | 90 | 25 | 165 | $16,500 |

Hardware illustration from prior planning: $2,600 computer + $300 external storage + $200 backup + $150 UPS = $3,250; 30 W average × 24 × 365 × 3 × $0.25/kWh = $197.10; $3,447.10 total (illustrative, not quoted or approved configuration). Sharadar $69 monthly or prior advertised $499 yearly, on-demand EODHD $19.99/month; verify before purchase. Full aggregate direct cash model and trade-offs Q5.9.
