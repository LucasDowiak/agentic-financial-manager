# Financial Manager — Data Architecture

Status: Phase 3 conceptual baseline, 2026-12-04. Companion to REQUIREMENTS.md and GOALS_AND_CAPABILITIES.md. Initial means the first release of the relevant module, not necessarily release 1. Future items are not MVP obligations. Phase 5 approved technology choices are recorded in TECHNOLOGY_SELECTION.md; physical design and qualification remain for Codex technical planning.

## 1. Acquisition

- Hybrid external financial services and locally managed datasets; standardized multi-provider adapters, with no obligation to subscribe to multiple providers initially.
- Retain historical data locally where licensed; support offline research on locally retained datasets. Provider-managed data may require connectivity.
- Select providers per dataset; record provenance, retrieval times, capabilities, authentication requirements, quotas and licensing. Preserve internally generated research when switching providers, subject to contractual rights.
- Initial target: 20 years of daily historical US equity and ETF data where available, daily and on-demand updates; $50–100 monthly incremental operating budget. No intraday streaming.

## 2. Security universe

| Area | Initial | Future |
|---|---|---|
| Indices | S&P 500, Russell 1000, Russell 2000, Russell 3000 as reference coverage targets, subject to data qualification; exact historical commercial membership is not mandatory | S&P MidCap 400, S&P SmallCap 600, Nasdaq-100, Dow Jones Industrial Average, sector indices |
| Universe operations | Static and dynamic point-in-time universes, unions, intersections, exclusions, manual watchlists, independent ETF universes | Portfolio-based, rule-based and fundamental-based universes |
| Security lifecycle | Historical membership, delisted histories, persistent identifiers, historical ticker mappings, IPO/listing dates, dividends, splits, mergers and acquisitions | Trading suspension records |

Dynamic point-in-time universes are the default for historical research. Support configurable absolute market capitalization, relative ranks/percentiles and historical index membership where available; small, mid and large caps in scope. Exact commercial index constituent coverage is not mandatory; actual eligibility rules are strategy driven. Coverage is conditional on provider quality and cost; never silently substitute current constituents. Separate research universes, benchmarks and holdings; deduplicate overlapping indices. Preserve terminal outcomes for delisted securities where supported and disclose gaps or survivorship limitations. Proposed fallback: shorten the supported historical interval rather than claim biased data are point-in-time complete.

## 3. Logical model and schemas

Layered model: raw source data (where licensed), normalized canonical financial data, derived analytical datasets. These are logical boundaries, not necessarily distinct databases.

Initial entities: securities, effective-dated identifiers, exchanges, trading calendars, daily market observations, corporate actions, indices, index membership intervals, benchmark observations, research universe definitions, providers, ingestion records, features and their configuration metadata. Portfolio account, transaction, position and tax-lot entities arrive with their relevant modules; fundamentals and macroeconomic observations are future.

Initial requirements: canonical internal schemas, persistent internal security IDs, historical provider ID mappings, exchange/calendar entities, explicit currency and units, schema validation, effective-dated security/index relationships, information availability and ingestion timestamps, revision timestamps where available, record-level provenance, standardized canonical datasets, separate derived datasets and indicator configuration metadata. Comprehensive bitemporal modeling, full revision history and automated schema evolution are future.

Price support: unadjusted OHLCV, split-adjusted OHLCV, dividend-adjusted prices, explicit corporate actions, historical adjustment factors and benchmark total-return series. Availability is conditional on provider capabilities. Persist a reduced sufficient canonical dataset rather than every price representation. Prefer raw OHLCV plus necessary actions/factors where feasible; final base series depends on provider. Derive alternate representations when reliably reconstructible, otherwise identify unsupported representations. Document adjustment methods, avoid double-counting corporate actions, and account for information availability at evaluation time.

Proposed conventions: exchange-local trading session dates, UTC timestamps, explicit missingness, observation keys including security/provider/session and applicable version, membership validity intervals; physical schema and keys remain for Stage 2.

## 4. Storage architecture

Approved hybrid analytical and transactional storage: DuckDB for analytical queries and DuckDB and Parquet for canonical analytical persistence, SQLite for transactional state; PostgreSQL when justified. Qualification and workload benchmarks pending. Physical partitioning deferred to Stage 2.

| Area | Initial | Future |
|---|---|---|
| Storage | Local analytical and transactional storage, columnar financial storage, standardized SQL interface, Python access | Cloud object storage, managed remote databases |
| Optimization | Reduced canonical datasets, on-demand price representations, invalidation/refresh, compression, configurable partitioning | Automated storage optimization, storage tiering |
| Access | Bulk historical retrieval, date/security queries, batch writes, portfolio transactional integrity, concurrent reads, controlled concurrent writes, portable exports | Automatic local-to-cloud synchronization |

Approved boundaries: canonical analytical datasets in DuckDB and Parquet, with authority defined per dataset; application metadata and portfolio accounting in SQLite. Workflow/job and experiment tracking framework/storage details remain open; avoid duplicate authoritative state. Use a controlled writer/publication interface and consistent read views; cross-store publication, atomicity and crash recovery must be designed explicitly, because SQLite transactions do not cover writes to DuckDB or Parquet. Avoid duplicated authoritative datasets; benchmark partitioning and concurrency before committing.

## 5. Ingestion

Standardized framework with configurable validation/acceptance and incremental updates plus configurable historical refresh.

| Area | Initial | Future / excluded |
|---|---|---|
| Mechanisms | Common adapters, APIs, bulk files, manual imports, provider-managed access | Webhooks future; real-time streaming excluded |
| Modes | Full historical backfills, daily increments, gap recovery, targeted security/date ranges, historical refresh and corrections | Automatic provider failover future |
| Extraction and persistence | Rate-limit management, pagination/batching, configurable concurrency, temporary raw staging, batch canonical writes, idempotent upserts, controlled commits, persistent checkpoints | — |
| Tracking/recovery | Persistent job metadata, dataset/security coverage, partial success, quarantine, transient retries, correction-driven invalidation of affected derived data, affected experiment flags | Automated reruns of affected backtests future |

Logical flow: adapter → extraction → staging → normalization → validation → controlled publication → checkpoint/coverage update → downstream invalidation and refresh. Maintain job IDs, provider/dataset, requested and received coverage, timestamps, counts, status, error details and checkpoint. Checkpoints must reflect committed data. Preserve previously validated data on failures; block workflows that require invalid/inadequate inputs. Never silently overwrite completed experiments after source corrections. Exact refresh windows, provider limits and commit mechanism are unresolved.

## 6. Transformations and feature engineering

Hybrid SQL and Python execution; hybrid Python/configuration feature definitions; lightweight feature registry; dependency-aware incremental computation with full recomputation fallback. R is a first-class initial statistical research and optimization language, not a required core production runtime. Reuse existing R time-series and macro-econometric research; macroeconomic data infrastructure remains future unless explicitly amended. Indicator prioritization, the specific indicator inventory, and caching are deferred to strategy R&D.

| Area | Initial | Future |
|---|---|---|
| Financial transformations | Adjusted prices, simple/log returns, cumulative/annualized returns, benchmark-relative returns, calendar alignment, point-in-time joins, resampling/aggregation | Multi-currency transformations |
| Features | Support for technical and custom features, with the specific inventory and priorities determined during strategy R&D | Fundamental, macroeconomic and ML-derived features |
| Management | Standard transformation interface, configuration parameters, registry, implementation versions, dependencies, incremental computation, shared intermediates, automatic invalidation | Dedicated feature store, distributed computation |
| Research datasets | Strategy-specific construction, point-in-time availability, historical universe filtering, warm-up, missing-value policies, leakage prevention, training-only normalization, configurable feature selection | Automated feature discovery and selection/optimization |

Feature metadata includes inputs, parameters, implementation version, price basis, warm-up, output schema, and availability. If strategy R&D selects caching, record its policy and include relevant input fingerprints and universe in cache identities. Invalidate affected dependencies following corrections; recompute full suffix or dataset where incremental updates are unsafe. Enforce historical availability and execution timing, including cross-sectional eligibility and training-only fitting. Maintain a single authoritative production implementation per calculation unless justified.

Python/R interoperability: shared portable Parquet datasets, Arrow-compatible interfaces and controlled DuckDB access; registered independent R scripts and VS Code research workflows. Date-pinned Posit Public Package Manager CRAN snapshots plus runtime/package metadata. Qualified portable R-generated parameters, signals and targets may feed initial execution through independent Python validation. Direct production invocation remains future. Specific libraries, binary compatibility and strategy-specific artifacts require qualification.

## 7. Quality and validation

Critical / Warning / Informational severity; preserve missing values and attempt recovery; flag anomalies without automatic modification. Numerical acceptance thresholds deferred until provider evaluation; basic validation is initial.

| Area | Initial | Future |
|---|---|---|
| Foundational | Schema/types, required fields, duplicates, financial constraints, OHLC relationships, security IDs, referential integrity, trading calendars, point-in-time temporal validation, corporate action consistency | — |
| Completeness/statistical quality | Dataset/security completeness, historical gaps, freshness, configurable anomaly detection, rolling outliers, stale/unchanged prices | ML anomaly detection, continuous automated cross-provider reconciliation |
| Acceptance/remediation | Configurable severity, dataset-specific acceptance, quarantine, automatic gap recovery, manual resolution, explicit missing values, strategy-specific requirements, correction audit records | Automatic statistical imputation, automated anomaly correction |
| Monitoring/testing | Quality dashboard, security-level reports, historical issues, validation summaries, reference datasets, ingestion-time checks, manual cross-provider comparisons | Comprehensive automated integrity tests, notifications, provider scorecards |

Critical violations reject/quarantine affected records and block dependent workflows as appropriate; warnings preserve observations and apply acceptance policy; informational records do not block. Measure expected observations relative to listing lifecycle and exchange calendar; distinguish missing, not applicable and unavailable. Do not infer that outliers are errors or silently forward-fill execution prices. Cross-provider comparisons must align adjustment methodology and session conventions. Numerical thresholds, exact rules and algorithms require representative provider data.

## 8. Lifecycle, retention and portability

Retain all acquired canonical history where licensed; 20 years is an acquisition target, not a rolling deletion limit. Indefinite irreplaceable financial record retention. Metadata-based reproducibility plus selective snapshots where licensed. Explicit authorization for protected data deletion; automatic cleanup for reconstructible/temporary data. Specific retention periods deferred.

| Area | Initial | Future |
|---|---|---|
| Retention | Dataset-specific policies, long-term canonical retention, indefinite irreplaceable records, configurable raw and log retention, expiry policies for any caches selected during strategy R&D, temporary cleanup, protected deletion authorization | Automated archival storage, automatic tiering |
| Reproducibility | Persistent configurations and summary results, configurable detailed backtest retention, source IDs/fingerprints, strategy/transformation versions, software environment metadata, selective snapshots | Comprehensive dataset versioning, automated experiment archival |
| Portability | Parquet/CSV exports, JSON metadata, YAML configs, Excel-compatible reporting, Python/R interoperability, database backup/restore, provider-independent schemas | Comprehensive migration archives, automated cloud synchronization |
| Governance | Dataset-level licensing metadata, provider retention/export restrictions, termination policies, provenance, manual compliance review | Automated licensing enforcement and retention compliance auditing |

Proposed lifecycle classes: authoritative canonical data; irreplaceable user records; research artifacts; reconstructible analytical caches; temporary operations data. Protect active jobs and protected experiment snapshots from cleanup. Maintain daily local backups of irreplaceable data and test restoration per Phase 2. Licensing restrictions apply to raw data, canonical observations, derived data, snapshots, exports and backups; evaluate rights before acquisition and termination. Mandatory contractual deletion obligations must be handled through an established reviewed policy. Fingerprints detect changed inputs but do not recreate old datasets; exact reproducibility requires retained inputs and compatible software environments.

## 9. Open decisions and handoff

| Decision | Resolution |
|---|---|
| Sharadar primary/EODHD on demand selected; actual point-in-time coverage, licensing and pricing | Provider qualification; Q5.9 provisional budget approved |
| Canonical price basis and reconstruction capabilities | Provider evaluation |
| Foundational libraries/hardware selected; specialized libraries, compatibility and database benchmarks | Strategy R&D / Stage 2 |
| Physical schemas, partitioning, concurrency and cross-store publication/recovery | Stage 2 |
| Quality thresholds and historical refresh intervals | Provider evaluation / Stage 2 |
| Retention periods, archival and backup implementation | Provider/storage evaluation / Stage 2 |

Phase 5 provider and storage selections are approved in TECHNOLOGY_SELECTION.md; no paid subscription, hardware purchase, or physical database design is authorized. Proposed implementation details are distinguished from selected requirements above. Deterministic security and testing requirements are approved in EVALUATION.md; agent-specific authorization design deferred until deterministic development and validation.

## 10. Phase 5 checkpoint amendments (2026-12-11)

Approved Q5.1 and Q5.3: ownership-first hybrid dataset-specific acquisition; prioritize long-term licensed personal retention after cancellation, specialist subscriptions allowed if justified; Sharadar primary, EODHD on demand. Historical security reference and essential corporate actions initial, expanded reference/events must not block initial. Dynamic configurable point-in-time cap/rank/membership universes, all cap sizes; exact index membership coverage not mandatory. Targeted provider qualification and progressive module validation; comprehensive automated cross-provider reconciliation future. Validate prices/corporate actions, terminal delisting outcomes, benchmark semantics, coverage, corrections, retention and portability before use.

DuckDB and Parquet canonical for analytical datasets, DuckDB for analytical queries, SQLite transactional; PostgreSQL when justified. Controlled publication and consistent dataset revision references, protect active readers and protected snapshots; DuckDB and Parquet writes remain outside SQLite transactions. Exact protocol and schema deferred. Restic encrypted independent physical local backups, application-consistent SQLite, DuckDB and Parquet snapshots; Time Machine complementary, cloud/offsite future. Retention periods and RPO/RTO deferred.

Q5.4: hybrid Polars/pandas/NumPy/PyArrow/SciPy, project-owned feature/metric definitions. Indicator prioritization, the specific indicator inventory, and caching are deferred to strategy R&D. TA-Lib remains conditional on qualification. R first-class research/optimization, Posit snapshot package management, portable qualified outputs for initial execution; tracking framework deferred. See TECHNOLOGY_SELECTION.md; no new vendor purchase or data transfer authorized. All other Phase 3 requirements retained.

## 11. Phase 5 completion integration (2026-12-11)

Shared project-owned financial calendar (Q5.5.2), Prefect orchestration with controlled publication, durable domain checkpoints and recovery (Q5.5.1–4), project-owned data-quality monitoring (Q5.5.5), portable resolved configuration and native export contracts (Q5.6.3/5), structured logs and independent audit (Q5.6.6) integrate with this data architecture. Domain services retain authority; Prefect run success is not evidence of data acceptance. Publication and checkpoints require verified committed revisions, preserve prior valid revisions, and respect licensed retention. Export metadata preserves financial semantics and licensing. No data storage/schema change or new dataset acquisition authorized. See TECHNOLOGY_SELECTION.md and PHASE5_COMPLETION.md.

## 12. Phase 6 data qualification and lifecycle amendments (2026-12-11)

EVALUATION.md §§4–6, 9–10 governs qualification depth. Approved provider, storage and canonical price choices unchanged. Qualification is not yet empirically established.

- Q6.4.1: targeted empirical qualification of coverage across cap sizes, identifiers/lifecycle, point-in-time availability, delistings/terminal outcomes, corporate actions and price basis, benchmark semantics, sampled independent references, licensing/retention, API reliability and throughput. Qualify by dataset and interval before dependent use; shorten unsupported history rather than assume coverage. Comprehensive cross-provider reconciliation/scorecards future.
- Q6.4.2: severity-based acceptance and downstream enforcement, automated ingestion/transformation checks, quarantine, targeted reprocessing, auditable corrections and quality dashboard. Exact severity mappings and tolerances remain open. Comprehensive automated remediation future.
- Q6.4.3: canonical correction history, fingerprints, selective snapshots and sufficient retained inputs for reproducible experiments, experiment lineage, affected derived-data invalidation/recomputation and outdated research flags. No silent replacement of historical experiment results; full bitemporal/revision retention and automatic experiment reruns future.
- Q6.5.3/Q6.6.3: documented units and precision, exact monetary representation where relevant, numerical tolerances, Python/R artifact schema/provenance and reproducibility. Stage 2 defines physical schema and qualification fixtures; specialized features, caching, engines and experiment tracking remain strategy-driven.
- Q6.9: encrypted application-consistent Restic backups, coordinated SQLite/DuckDB/Parquet recovery and periodic restoration checks, dataset-specific backup cadence. Prioritize irreplaceable records/licensed history and designated research artifacts; exact schedules, retention and RPO/RTO remain Stage 2. Financial reconciliation before resumption, invalidate old approvals; no replay.
- Q6.10: basic Intel performance testing, representative workload benchmarks on Mac Studio before binding numerical targets. No procurement or implementation authorized.

## Phase 7 roadmap amendment (2026-12-13)
M1 broad qualified core market data (target 20 years subject to provider/interval qualification), representative historical subset, then daily pipeline, then full backfill. Canonical prices, adjustments, returns, calendar and PIT universe queries foundational; rolling/features/indicator infrastructure driven by M2 strategy R&D. SQL/Python/R/CLI/Prefect access and monitoring before dashboard; no waiver of data integrity, lineage or recovery. Formal M1 acceptance includes defined scheduled operation period, duration Stage 2. Fundamentals/macro deferred; see PLANS.md.
