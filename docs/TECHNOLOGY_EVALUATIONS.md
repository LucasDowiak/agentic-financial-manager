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

## Q5.5.1 Orchestration (Prefect approved)

| Candidate | Original vector | Revised vector | Raw /40 | Unweighted /100 | Weighted /100 | Original weighted (recomputed) /100 |
|---|---|---|---:|---:|---:|---:|
| Custom | 4, 5, 4, 2, 3, 5, 4, 4 | 4, 5, 4, 2, 3, 5, 4, 4 | 31 | 77.5 | 80 | 80 |
| Prefect | 5, 5, 5, 5, 4, 4, 4, 4 | 5, 5, 5, 5, 4, 4, 4, 4 | 36 | 90 | 94 | 94 |
| Dagster | 5, 5, 5, 3, 4, 4, 4, 3 | 5, 5, 5, 3, 4, 4, 4, 3 | 33 | 82.5 | 89 | 89 |
| Luigi | 3, 5, 4, 4, 4, 4, 3, 4 | 3, 5, 4, 4, 4, 4, 3, 4 | 31 | 77.5 | 78 | 78 |
| Airflow | 5, 5, 5, 2, 4, 4, 5, 1 | 5, 5, 5, 2, 4, 4, 5, 1 | 31 | 77.5 | 86 | 86 |

## Limits and economic TCO

Earlier score vectors for Q5.1.1/2/4/5 and Q5.2.1/2 were not recoverable in the available checkpoint context; do not invent them. These decisions remain approved. Q5.1.3 and hardware scores retain historical direct price-related estimates pending final verified cash model. Q5.3.6 cloud and Q5.4.6 managed tracker cost scores are hypothetical paid scenarios, not verified pricing. Q5.5.1 Prefect approved; Airflow deployment gates conflict with native macOS/SQLite. Historical custom category retained without inventing separate APScheduler/custom scores. Rankings do not establish empirical qualification.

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

Hardware illustration from prior planning: $2,600 computer + $300 external storage + $200 backup + $150 UPS = $3,250; 30 W average × 24 × 365 × 3 × $0.25/kWh = $197.10; $3,447.10 total (illustrative, not quoted or approved configuration). Sharadar $69 monthly or prior advertised $499 yearly, on-demand EODHD $19.99/month; verify before purchase. Full aggregate direct cash model and trade-offs approved provisionally in Q5.9; see PHASE5_COMPLETION.md.

## Phase 5 completion additions (Q5.5.2–Q5.7.2)

Historical provisional vectors preserved; raw/unweighted/weighted and economic hours calculated mechanically. Deferral options not scored. Q5.5.1 historic custom category does not distinguish APScheduler versus fully custom; no new separate scores invented. Cost score 5 remains provisional for no demonstrated incremental mandatory local licensing difference; paid-provider calendar C and future LLM strategies retain scenario assumptions. Scores are not empirical results. Q5.7.2 is historical proposal only; no SDK selected.

### Q5.5.2 Calendar architecture

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Native checks | 3, 5, 3, 5, 3, 4, 5, 5 | 33 | 82.5 | 78 | 12 | 6 | 0 | 30 | $3,000 |
| B Shared calendar | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 25 | 6 | 0 | 43 | $4,300 |
| C External provider | 5, 3, 4, 4, 4, 2, 4, 3 | 29 | 72.5 | 76 | 25 | 8 | 0 | 49 | $4,900 |
| D Custom calendar | 5, 5, 4, 2, 2, 5, 5, 3 | 31 | 77.5 | 83 | 60 | 15 | 0 | 105 | $10,500 |

### Q5.5.2 Calendar library candidates

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| exchange_calendars | 5, 5, 4, 5, 4, 5, 4, 5 | 37 | 92.5 | 94 | — | — | — | — | — |
| pandas_market_calendars | 5, 5, 4, 5, 4, 5, 4, 4 | 36 | 90 | 93 | — | — | — | — | — |

### Q5.5.3 Jobs/resources

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Native | 4, 5, 4, 5, 4, 3, 3, 5 | 33 | 82.5 | 84 | 20 | 5 | 0 | 35 | $3,500 |
| B Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 45 | 10 | 0 | 75 | $7,500 |
| C Separate queue | 5, 5, 4, 3, 3, 4, 4, 2 | 30 | 75 | 83 | 65 | 15 | 0 | 110 | $11,000 |
| D Custom workers | 5, 5, 4, 2, 3, 5, 4, 2 | 30 | 75 | 83 | 120 | 25 | 0 | 195 | $19,500 |
| E Distributed | 5, 5, 4, 2, 3, 4, 5, 1 | 29 | 72.5 | 81 | 100 | 25 | 0 | 175 | $17,500 |

### Q5.5.4 Recovery

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Native | 3, 5, 3, 5, 3, 3, 4, 5 | 31 | 77.5 | 75 | 25 | 8 | 0 | 49 | $4,900 |
| B Hybrid | 5, 5, 5, 4, 5, 5, 4, 4 | 37 | 92.5 | 96 | 65 | 15 | 0 | 110 | $11,000 |
| C Custom | 5, 5, 5, 2, 3, 5, 4, 2 | 31 | 77.5 | 86 | 170 | 35 | 0 | 275 | $27,500 |
| D Specialized framework | 5, 5, 5, 2, 4, 3, 4, 1 | 29 | 72.5 | 83 | 110 | 25 | 0 | 185 | $18,500 |

### Q5.5.5 Monitoring

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Native | 3, 5, 3, 5, 4, 3, 4, 5 | 32 | 80 | 77 | 20 | 5 | 0 | 35 | $3,500 |
| B Hybrid | 5, 5, 5, 4, 4, 5, 4, 4 | 36 | 90 | 94 | 55 | 10 | 0 | 85 | $8,500 |
| C Custom | 5, 5, 5, 2, 3, 5, 4, 2 | 31 | 77.5 | 86 | 130 | 25 | 0 | 205 | $20,500 |
| D Dedicated platform | 5, 5, 4, 2, 4, 4, 5, 1 | 30 | 75 | 83 | 100 | 25 | 0 | 175 | $17,500 |

### Q5.6.1 Dashboard

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Streamlit | 5, 5, 5, 5, 4, 4, 4, 5 | 37 | 92.5 | 95 | 80 | 20 | 0 | 140 | $14,000 |
| B Dash | 5, 5, 5, 4, 4, 4, 4, 4 | 35 | 87.5 | 92 | 120 | 25 | 0 | 195 | $19,500 |
| C Panel | 5, 5, 5, 4, 4, 4, 4, 3 | 34 | 85 | 91 | 130 | 25 | 0 | 205 | $20,500 |
| D NiceGUI | 5, 5, 4, 4, 4, 4, 4, 4 | 34 | 85 | 89 | 140 | 25 | 0 | 215 | $21,500 |
| E Multiple | 5, 5, 4, 2, 3, 4, 4, 2 | 29 | 72.5 | 81 | 180 | 40 | 0 | 300 | $30,000 |
| F React | 5, 5, 5, 2, 4, 5, 5, 2 | 33 | 82.5 | 89 | 300 | 60 | 0 | 480 | $48,000 |

### Q5.6.2 Interfaces

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A argparse | 4, 5, 4, 4, 5, 5, 5, 5 | 37 | 92.5 | 90 | 40 | 10 | 0 | 70 | $7,000 |
| B Typer | 5, 5, 5, 5, 4, 5, 5, 5 | 39 | 97.5 | 98 | 35 | 8 | 0 | 59 | $5,900 |
| C Click | 5, 5, 5, 4, 5, 5, 5, 4 | 38 | 95 | 97 | 45 | 10 | 0 | 75 | $7,500 |
| D FastAPI-first | 5, 5, 5, 3, 4, 4, 4, 2 | 32 | 80 | 88 | 100 | 20 | 0 | 160 | $16,000 |
| E Selective HTTP | 5, 5, 5, 3, 4, 5, 4, 3 | 34 | 85 | 91 | 75 | 15 | 0 | 120 | $12,000 |

### Q5.6.3 Configuration

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Standard | 4, 5, 4, 3, 4, 5, 5, 5 | 35 | 87.5 | 86 | 45 | 10 | 0 | 75 | $7,500 |
| B Pydantic Settings | 5, 5, 5, 5, 4, 5, 5, 5 | 39 | 97.5 | 98 | 30 | 7 | 0 | 51 | $5,100 |
| C Hydra | 5, 5, 5, 3, 4, 4, 5, 3 | 34 | 85 | 90 | 45 | 10 | 0 | 75 | $7,500 |
| D Database | 4, 5, 4, 3, 4, 3, 5, 3 | 31 | 77.5 | 80 | 65 | 15 | 0 | 110 | $11,000 |
| E Enterprise | 5, 5, 4, 2, 4, 3, 4, 1 | 28 | 70 | 80 | 100 | 25 | 0 | 175 | $17,500 |

### Q5.6.3 Credential backends

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Environment/files | 3, 5, 2, 5, 2, 5, 5, 5 | 32 | 80 | 75 | 10 | 5 | 0 | 25 | $2,500 |
| Keychain | 5, 5, 4, 4, 4, 4, 5, 5 | 36 | 90 | 91 | 25 | 5 | 0 | 40 | $4,000 |
| Encrypted files | 5, 5, 4, 3, 4, 5, 4, 3 | 33 | 82.5 | 88 | 35 | 8 | 0 | 59 | $5,900 |
| Prefect blocks | 4, 5, 3, 5, 4, 2, 5, 4 | 32 | 80 | 80 | 20 | 6 | 0 | 38 | $3,800 |
| Local vault | 5, 5, 4, 2, 4, 4, 4, 1 | 29 | 72.5 | 82 | 60 | 15 | 0 | 105 | $10,500 |

### Q5.6.4 Visualization

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Plotly | 5, 5, 4, 5, 4, 4, 4, 5 | 36 | 90 | 92 | 40 | 10 | 0 | 70 | $7,000 |
| B Altair | 4, 5, 5, 5, 4, 4, 3, 5 | 35 | 87.5 | 89 | 55 | 12 | 0 | 91 | $9,100 |
| C HoloViz | 5, 5, 5, 3, 4, 4, 5, 3 | 34 | 85 | 90 | 75 | 15 | 0 | 120 | $12,000 |
| D Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 45 | 10 | 0 | 75 | $7,500 |
| E ECharts | 5, 5, 4, 4, 4, 4, 5, 4 | 35 | 87.5 | 90 | 60 | 12 | 0 | 96 | $9,600 |

### Q5.6.5 Reporting

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Native | 4, 5, 4, 5, 4, 4, 5, 5 | 36 | 90 | 88 | 30 | 10 | 45 | 105 | $10,500 |
| B Quarto | 5, 5, 5, 3, 4, 5, 4, 3 | 34 | 85 | 91 | 65 | 12 | 20 | 121 | $12,100 |
| C Hybrid | 5, 5, 5, 5, 4, 5, 5, 4 | 38 | 95 | 97 | 35 | 10 | 30 | 95 | $9,500 |
| D Custom | 5, 5, 4, 3, 3, 4, 4, 3 | 31 | 77.5 | 84 | 45 | 20 | 100 | 205 | $20,500 |
| E Notebooks | 4, 5, 5, 4, 3, 4, 4, 3 | 32 | 80 | 84 | 40 | 15 | 45 | 130 | $13,000 |

### Q5.6.6 Logging

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Standard | 4, 5, 4, 4, 5, 5, 5, 5 | 37 | 92.5 | 90 | 45 | 10 | 0 | 75 | $7,500 |
| B Hybrid | 5, 5, 5, 5, 4, 5, 5, 5 | 39 | 97.5 | 98 | 35 | 8 | 0 | 59 | $5,900 |
| C Loguru | 4, 5, 4, 4, 4, 4, 5, 5 | 35 | 87.5 | 86 | 40 | 10 | 0 | 70 | $7,000 |
| D OTel | 5, 5, 5, 3, 4, 5, 4, 3 | 34 | 85 | 91 | 65 | 15 | 0 | 110 | $11,000 |
| E Platform | 5, 5, 5, 2, 4, 4, 4, 1 | 30 | 75 | 85 | 110 | 25 | 0 | 185 | $18,500 |

### Q5.7.1 Provider strategy (future)

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A OpenAI | 5, 3, 4, 5, 4, 4, 5, 5 | 35 | 87.5 | 85 | — | — | — | — | — |
| B Anthropic | 5, 3, 4, 4, 4, 4, 5, 5 | 34 | 85 | 83 | — | — | — | — | — |
| C Google | 5, 3, 4, 4, 4, 4, 5, 5 | 34 | 85 | 83 | — | — | — | — | — |
| D Evaluation-driven | 5, 4, 5, 4, 4, 5, 4, 4 | 35 | 87.5 | 90 | — | — | — | — | — |
| E Multiple | 5, 3, 4, 3, 4, 5, 5, 2 | 31 | 77.5 | 80 | — | — | — | — | — |
| F Local | 3, 3, 4, 2, 3, 5, 3, 2 | 25 | 62.5 | 64 | — | — | — | — | — |

### Q5.7.2 SDK proposal (unapproved, deferred)

| Candidate | Vector | Raw /40 | Unweighted /100 | Weighted /100 | Initial h | Annual h | Future setup h | 3-year h | Economic cost at $100/h |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A Native directly | 5, 5, 4, 5, 4, 2, 5, 5 | 35 | 87.5 | 89 | 20 | 8 | 0 | 44 | $4,400 |
| B Adapters | 5, 5, 5, 3, 4, 5, 5, 4 | 36 | 90 | 93 | 50 | 12 | 0 | 86 | $8,600 |
| C LiteLLM | 4, 5, 4, 5, 4, 5, 4, 5 | 36 | 90 | 89 | 25 | 8 | 0 | 49 | $4,900 |
| D Hybrid | 5, 5, 5, 4, 4, 5, 5, 4 | 37 | 92.5 | 95 | 35 | 10 | 0 | 65 | $6,500 |
| E Agent framework | 5, 5, 4, 5, 4, 3, 4, 5 | 35 | 87.5 | 90 | 20 | 8 | 0 | 44 | $4,400 |
| F Gateway | 5, 5, 4, 3, 4, 5, 4, 2 | 32 | 80 | 87 | 55 | 15 | 0 | 100 | $10,000 |

## Reconciliation notes

Q5.5.3 custom worker weighted score corrected from 85 to 83; distributed from 82 to 81. Q5.5.4 native recovery from 76 to 75. Q5.5.5 native monitoring from 78 to 77, custom from 87 to 86, dedicated platform from 84 to 83. Other totals follow the recorded vectors, not the prose ranking. Calendar C assumes paid service (direct score 3); if 5, weighted 84. Existing Q5.1–5.5.1 rows are also recalculated by the checkpoint application script, including original weighted values, without changing vectors. See generated correction note for any changed historical cells. No selection changes.

Economic effort estimates overlap across job management, monitoring, recovery, UI, exports, validation and security. Q5.6.5 future setup is included in the comparison scenario, not initial scope. Q5.9 explicitly defers deduplicated engineering estimates to roadmap/Stage 2. See PHASE5_COMPLETION.md for direct cash scenarios.

### Historical ledger arithmetic check

Recomputed 77 historical score rows from existing original/revised vectors, without changing vectors.

No historical numeric cells required correction.
