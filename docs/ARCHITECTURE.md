# Financial Manager — Application and Agent Architecture

Status: Phase 4 conceptual baseline (2026-12-08), updated with approved Phase 5 completion amendments (2026-12-11). All eight Phase 4 questionnaires completed. Initial core, initial agent and initial execution refer to first release of the corresponding module, not first platform release. Future is subsequent enhancement; excluded is out of scope. Grouped requirement IDs below are proposed traceability identifiers, not separately approved implementation requirements. Diagrams and physical implementation examples are conceptual. Read with GOALS_AND_CAPABILITIES.md, REQUIREMENTS.md and DATA_ARCHITECTURE.md.

## 1. Application architecture
Approved: modular monolith; layered explicit financial domain boundaries; single codebase, multiple local execution processes; agent-independent core with future agent integration.

| ID | Initial core | Future |
|---|---|---|
| ARCH-001 | Modular financial domain packages, explicit responsibilities/interfaces, layered architecture, shared application service layer | Independently deployable microservices, plugin extensions |
| ARCH-002 | Provider-independent integrations and storage-independent data access | HTTP internal interfaces, external APIs |
| ARCH-003 | Central configuration; shared financial calculations, security universe, trading calendar, experiment registry, computational job management, reporting/export, centralized audit, governance and observability | |
| ARCH-004 | Single local codebase, separate background workers, independent scheduler/UI processes, configurable worker pool, headless execution | Remote workers, independently scalable services, distributed execution |
| ARCH-005 | Programmatic Python interfaces, language-independent research exchange, consistent UI service interfaces, LLM-independent deterministic services | Agent access, dynamic plugin discovery, independent service extraction |

Proposed logical domain inventory: financial data, quant research and experiment management first; early narrow trade execution after research/minimal accounting/Schwab read-only/local simulation/shadow; Tier 1 execution expansion and quantitative screening; Tier 2 portfolio accounting/analytics, coordinated strategies and investment tax; market intelligence, scenarios, comprehensive portfolio optimization and agent (future). Shared services need not be separate servers. Physical packages and IPC deferred.

```mermaid
flowchart TD
  UI[CLI / dashboard / Python API] --> S[Application services]
  W[Scheduler and workers] --> S
  A[Future agent] --> G[Controlled tool gateway]
  G --> S
  S --> D[Financial domain modules]
  D --> R[Data access and integration adapters]
  R --> P[Analytical and transactional storage]
  X[Configuration / audit / governance / observability] --- S
```

## 2. Deterministic financial services
Approved: shared calculation library with domain-specific services; deterministic authority, advisory LLM; lightweight command-query separation; versioned reusable strategies.

| ID | Initial core | Future |
|---|---|---|
| FIN-001 | Shared calculation library, domain business logic, LLM-independent computation, standardized conventions, explicit assumptions, reusable numerical/statistical algorithms, configurable random seeds, implementation versioning | |
| FIN-002 | Typed Python interfaces, structured input validation/output schemas, standardized errors, calculation provenance, unit/integration tests, composable services | HTTP service interfaces, external financial APIs |
| FIN-003 | Read-only query vs command separation, controlled mutations, transactional portfolio accounting, idempotency where applicable, rule validation, authoritative-change audit, transaction reconciliation | Comprehensive event sourcing, formal CQRS |
| FIN-004 | Versioned project-owned strategy definitions, Python/config logic, qualified portable model parameters/signals/targets, reusable signals, configurable entry/exit/sizing, strategy risk parameters, shared backtesting/screening logic, adherence monitoring, configuration validation, strategy/model/experiment/deployment/execution provenance. Shared live logic at initial execution | Agent-generated strategies, autonomous discovery |
| FIN-005 | Python analytical services, first-class independent R research and optimization, reuse existing R code, language-independent I/O, qualified R-generated parameters/signals/targets for initial execution, algorithm/model metadata, reproducible experiments, shared metric definitions, configurable methodology | Direct production R model invocation, automated cross-language validation |

Define financial conventions (price basis, corporate actions, annualization, cash flows, costs, tax lots) explicitly. Stochastic numerical algorithms are permitted with seed/environment metadata; not unconstrained LLM calculation. Reference/lifecycle financial correctness tests and lightweight domain-specific precision standards initial per Q6.5; comprehensive numerical assurance and cross-engine testing future. Hybrid project-owned backtesting architecture approved; specific engine selection deferred to strategy R&D. R is first-class research and optimization, not required production financial runtime. Qualified portable R artifacts are allowed at initial execution.

```mermaid
flowchart LR
  A[UI / scheduler / agent] --> Q[Queries]
  A --> C[Commands]
  Q --> D[Domain services]
  C --> V[Validate and authorize]
  V --> D
  D --> M[Shared calculation library]
  D --> P[Controlled persistence and audit]
```

## 3. Agent architecture and reasoning
Approved: hybrid workflow-driven and bounded planning; one logical agent with future multi-agent extensibility; provider-independent LLM interface with one primary model initially; hosted initially, local/hybrid future; task-dependent simplest sufficient execution pattern.

| ID | Initial agent | Future | Excluded |
|---|---|---|---|
| AGT-001 | Intent interpretation, task classification/routing, direct tool invocation, RAG, predefined workflows, multi-step decomposition, dynamic research plans, bounded iterative reasoning/tools, adaptive revision, intermediate evaluation, independent result verification | Open-ended autonomous research, autonomous strategy discovery, multi-agent deliberation | Self-modification of governing instructions |
| AGT-002 | Provider-independent interface, configurable primary provider/model, structured output validation, standardized model errors, capability registry, model/config version metadata, token/usage tracking | Multiple active providers, automatic model routing/failover, local open-weight inference, financial fine-tuning | |
| AGT-003 | Configurable iteration, tool call, token, monetary, duration and computational job limits; explicit termination, repeated failure/loop detection, cancellation/interruption, persistent task state, escalation on limits | Automatic budget adjustment | |
| AGT-004 | Claims grounded in evidence; distinguish facts/calculations/interpretations; structured research outputs, source references/provenance, assumptions/limitations, statistical uncertainty, data quality awareness, validation of generated claims, conflict identification, intermediate findings | Automated independent agent critique, calibrated agent confidence | |
| AGT-005 | Versioned instructions, configurable behavior/methodology/output preferences, user-defined objectives, approved strategy access, instructions separate from permissions, persistent action audits, user-controlled config changes | Agent configuration change proposals, automatic prompt optimization | Autonomous financial permission modification |

Simple queries avoid unnecessary planning. Independent verification initially means evidence/calculation checks, not another agent. Record observable plans, actions, evidence, configuration, versions and usage; do not require private model reasoning or promise identical LLM reruns.

```mermaid
flowchart TD
  U[User objective] --> C[Context and routing]
  C --> W[Registered workflow]
  C --> P[Bounded dynamic plan]
  W --> G[Authorization and budget gateway]
  P --> G
  G --> T[Registered tools]
  T --> F[Deterministic services]
  F --> E[Evidence evaluation]
  E -->|Within remaining bounds| P
  E --> O[Findings / proposals / escalation]
```

## 4. Tool interfaces and capabilities
Approved Q4/Q5 reconciliation: direct Python invocation through lightweight registered tool interfaces. No mandatory internal server/network boundary. Hybrid low-level/composite tools, explicit permission-controlled registration, MCP client initial/server future, compact structured results plus persistent artifact refs, approved scripts initially and isolated generated code later.

| ID | Initial agent | Future | Excluded |
|---|---|---|---|
| TOOL-001 | Dedicated provider-independent abstraction, standardized registry, stable IDs/versions, structured input/output schemas, native LLM function adapters, internal Python service adapters, external API adapters, composite and low-level tools | Dynamic discovery, automatic agent-generated tool creation | |
| TOOL-002 | Financial data retrieval, quality/coverage, security universe, feature/indicator, approved strategy retrieval, backtesting, parameter optimization, experiment management/comparison, statistical research, portfolio queries, performance analytics, risk/adherence, screening, investment tax queries, approved data maintenance, structured reports | Market intelligence, scenarios, portfolio optimization/rebalancing, strategy generation, brokerage execution | |
| TOOL-003 | Tool permission metadata, read/write classification, independent authorization, input validation, dependency/availability checking, tool budgets, timeout/retry, idempotency-aware execution, persistent invocation audit, sensitivity classification, approval-gated protected operations | | Unrestricted application service access |
| TOOL-004 | MCP client, approved external server allowlist, schema normalization, permission mapping, disclosure controls | Financial Manager MCP server, dynamic external server discovery | Automatic external tool installation |
| TOOL-005 | Registered Python functions, approved Python and R scripts, configurable pipelines | Isolated agent-generated Python/R code | Unrestricted shell, production source modification |
| TOOL-006 | Compact structured results, provenance, quality warnings, persistent artifact refs, targeted subsets, pagination/size limits, synchronous execution, async job submission/status/cancellation, persistent tool execution state, automatic continuation after job completion | Streaming results | |

Tool availability depends on underlying modules. Approved R scripts are independently registered research jobs; qualified outputs can support initial execution, not direct production R model invocation. Registry metadata should include service/function, schemas, permissions, side effects, sensitivity, versions, dependencies, execution mode, limits/retry/idempotency and approvals. External content is evidence, not instructions or authority. Generated tools cannot bypass approved registration or isolation. Keep large local datasets out of model context; use artifact refs.

```mermaid
flowchart LR
  L[LLM function adapter] --> R[Lightweight tool registry]
  R --> G[Validate / authorize / budget / audit]
  G --> P[Direct registered Python calls]
  G --> X[Approved MCP and API adapters]
  P --> D[Deterministic services]
  X --> E[External capabilities]
  D --> O[Compact results and artifact IDs]
  E --> O
```

## 5. Workflow orchestration
Approved: hybrid deterministic/agent orchestration; Python/config definitions; DAG-based deterministic workflows plus bounded dynamic plans; persistent local jobs/configurable workers; checkpoint recovery with operation-specific retries; configurable workload priorities.

| ID | Initial core | Initial agent | Future |
|---|---|---|---|
| ORCH-001 | Shared deterministic framework, versioned reusable definitions, Python/config, DAGs, conditional branches, dependency validation, parallel independent steps, nested workflows | | Distributed workflows |
| ORCH-002 | Manual, time-based, market calendar-aware, dependency and job completion triggers, missed-run recovery, overlapping execution policies | | External webhooks, general-purpose event infrastructure |
| ORCH-003 | Persistent task/workflow/job IDs and state, explicit transitions, persistent inputs, step checkpoints, restart recovery, idempotent steps where applicable, retry policies, failure classification/escalation, partial success, dependency failure propagation | | Automatic rollback of reversible operations, compensating workflows |
| ORCH-004 | Local background jobs, persistent registry, configurable worker pools/priorities/concurrency, coordinated writes, progress, cancellation/interruption, resumable jobs, time/resource logging, reserved capacity | | Automatic resource allocation, remote workers, distributed scheduling |
| ORCH-005 | | Invoke workflows and submit jobs, persistent dynamic plans, conditional execution, bounded revision, async suspension/resumption, automatic continuation on completion, persistent remaining budgets, approval-gated suspension/resumption, cancellation, escalation | Independent initiation of new tasks, parallel independent agent tasks |
| ORCH-006 | Monitoring dashboard, persistent history, structured logs, input/output provenance, task/workflow/job/artifact relationships, manual retry/recovery | Pending approval visibility, budget monitoring, agent/tool traceability | Failure notifications, automated service recovery, workflow performance regression monitoring |

Proposed logical hierarchy objective/task/workflow/job/attempt/artifact. Persist inputs, versions, dependencies, checkpoints, budgets, approvals and outcomes. Resume from durable state without resetting authority or budgets. Dynamic plans may submit successive DAGs instead of arbitrary cycles in the deterministic engine. Parallel jobs within a task do not imply concurrent independent agent tasks. Local completion triggers are not general event-driven infrastructure. Reconcile uncertain financial submissions before retry; basic database transactional rollback is not deferred by generalized workflow compensation being future. No continuous LLM inference while waiting for jobs.

```mermaid
flowchart TD
  T[Manual / scheduled / dependency / agent] --> W[Workflow coordinator]
  W --> G[Preconditions and policy]
  G --> J[Persistent jobs]
  J --> P[Local workers]
  P --> S[Deterministic services]
  S --> A[Durable artifacts and checkpoints]
  A --> J
  J -->|Completion| W
  J -->|Resume authorized task| AG[Future agent]
```

## 6. Agent memory and knowledge
Approved: hybrid structured memory/retrieval; reuse local storage/lightweight indexes; structured first, full-text and selective semantic; task-specific budget-aware assembly and compaction; automatic operational memory, explicit approval for authoritative preferences; authoritative records prevail; local persistent memory with controlled external disclosure.

| ID | Initial agent | Future | Excluded |
|---|---|---|---|
| MEM-001 | Structured persistent memory, temporary working memory, persistent task memory, long-term episodic memory, conversation history/summaries, task-specific retrieval, version metadata, provenance/source references, provider-independent interfaces | | Hosted provider-managed persistent memory |
| MEM-002 | Investment objectives/preferences, approved strategy/risk references, authoritative service retrieval, versioned profile, explicit approval for material profile changes, analytical methodology preferences | Inferred preference learning | Autonomous modification of approved objectives |
| MEM-003 | Research projects, hypotheses, experiment refs, findings/conclusions, limitations/uncertainty, rejected hypotheses, outstanding questions, recommendation history, user decisions, rationale/evidence, research/strategy version relationships | Automated longitudinal synthesis | |
| MEM-004 | Structured retrieval, metadata filters, keyword/full-text, selective semantic retrieval, provider-independent interfaces, source attribution, relevance, freshness/temporal filters, internal research/methodology indexing | External news/filings, personal documents, dedicated vector database, knowledge graph representation/construction | |
| MEM-005 | Task-specific context, token budgets, authority prioritization, relevant history selection, compaction, persistent artifact refs, targeted evidence retrieval, deduplication, preserve governing instructions/objectives/approved constraints, model-specific capacity | Automatic retrieval optimization | |
| MEM-006 | Local persistence, sensitivity classification, external disclosure controls, minimization, timestamps/revisions, approval/verification status, distinguish approved facts/inferences, conflict/staleness detection, user review/correction, user-controlled protected deletion, retention, index cleanup, backup/restore, export/portability | Automated consolidation and quality auditing | Autonomous protected memory deletion |

Logical hierarchy: governing policies; approved investment profile; authoritative financial records; episodic research/decisions; task memory; temporary model context. Authority is source-specific (ledger holdings, strategy registry rules, authorization service permissions). Never substitute recollection for current records or silently resolve conflicts between approved records. Summaries cannot replace exact approvals or authoritative numerical evidence. Local-first persistence does not authorize external disclosure; check licensing and provider retention/training terms. Credentials remain outside context. Proposed candidates: SQLite structured/full-text, DuckDB/Parquet artifacts, local documents, embedded semantic index. No embedding model selected.

```mermaid
flowchart TD
  T[Task] --> R[Retrieval coordinator]
  R --> S[Structured services]
  R --> F[Full-text index]
  R --> V[Selective semantic index]
  S --> C[Authority / freshness / provenance]
  F --> C
  V --> C
  C --> P[Disclosure and context budget controls]
  P --> L[Temporary model context]
```

## 7. Human approval and autonomy
Approved: bounded delegation initially, proactive future; hierarchical deny-by-default permissions; explicit individual or enumerated batch approvals; action-bound expiring approvals with revalidation; strategy-specific risk first, portfolio-wide engine future; fail closed for protected actions, qualified partial analytical results; independent intervention and execution kill switch.

| ID | Initial core | Initial agent | Initial execution | Future | Excluded |
|---|---|---|---|---|---|
| AUTH-001 | | Capability-specific autonomy, hierarchical deny-by-default, tool permissions, task scope/expiry, independent enforcement, user-controlled/versioned policies | | | Automatic permission escalation, unrestricted autonomous financial execution |
| AUTH-002 | | Structured protected requests, persistent registry, approval/rejection, modification/resubmission, expiry/revocation, exact parameter binding, evidence, decision audit | Individual and enumerated batch approval, final authorization validation, single-use authorization | Bounded parameter tolerances | Standing authorization for unspecified trades |
| AUTH-003 | Strategy risk parameters, sizing constraints, allocation/drift, exposure/concentration, adherence | Risk constraint validation in recommendations | Freshness, available cash/account eligibility, order parameters/business rules, duplicate prevention, external reconciliation before retry | Portfolio-wide risk engine/enforcement, automated stress testing | Agent override of approved constraints |
| AUTH-004 | Protected deletion approval, configured routine maintenance and reconstructible cleanup | Approval for material objectives, approved strategies, material risk changes, discretionary authoritative accounting corrections; external disclosure policy; credential isolation | | | Agent governing instruction modification, autonomous permission modification |
| AUTH-005 | Core independence during shutdown | Global pause/shutdown, task cancellation, tool disabling, revocation, read-only mode, escalation on ambiguous objectives/conflicts/insufficient evidence/budgets, fail-closed protected execution | Execution kill switch, manual brokerage reconciliation | | Automatic emergency liquidation |
| AUTH-006 | | Persistent authorization history, proposal/evidence traceability, action/approval links, pending approval dashboard, visible permissions, rejection/failure history, policy/constraint provenance, approval/execution history export | Actual external outcome records | Automated permission audit, approval notifications, unusual behavior detection | |

Effective authority is intersection of global/user/capability/tool/task/action restrictions. Proposed autonomy levels 0 information, 1 analysis, 2 delegated tasks (initial); 3 proactive recommendations (future); 4 unapproved financial execution (excluded). Approval necessary but not sufficient: validate current state and constraints before submission. Material changes require renewed approval. Track each batch member, prevent duplicate submission and reconcile uncertain outcomes; exact partial-fill/batch recovery open. Kill switch blocks new submissions, not guaranteed cancellation of broker orders or liquidation. No numerical risk thresholds approved. Core protected deletion controls apply before agent.

```mermaid
flowchart TD
  P[Proposed action and evidence] --> V[Preliminary validation]
  V --> A[Human approval request]
  A -->|Rejected / expired / revoked| B[Block and audit]
  A -->|Approved exact parameters| R[Revalidate policy and financial state]
  R -->|Invalid| B
  R -->|Valid| E[Consume authorization and submit]
  E --> C[Reconcile outcome and audit]
  C -->|Uncertain| H[Block blind retry and escalate]
```

## 8. Extensibility and multi-agent architecture
Approved: single logical agent with specialized profiles initially; future hierarchical direction, exact coordination model deferred until multi-agent evaluation; explicit registered extensions first/dynamic plugins later; shared authoritative knowledge and agent-specific working context; centralized authorization with inherited restricted permissions and parent budgets; adoption only after demonstrated improvement over single-agent baseline.

| ID | Initial core | Initial agent | Initial execution | Future | Excluded |
|---|---|---|---|---|---|
| EXT-001 | | Provider-independent runtime, explicit capability registration/versioning, configurable task profiles, profile instructions/tool subsets/knowledge/methodologies, config validation, task routing, profile switching | | Dynamic capability discovery, automatic capability generation | |
| EXT-002 | Documented module extension interfaces, registered financial data adapters, custom feature/calculation/strategy registration, reusable workflow registration | Registered tool extensions, knowledge adapters, explicit config-based activation | Registered brokerage adapters | Dynamic plugin discovery, independently packaged plugins, third-party marketplace | Autonomous extension installation |
| EXT-003 | | | | Hierarchical coordinator; specialized quant research, portfolio, risk, market intelligence, tax, strategy discovery, verification, scenario agents; sequential/parallel delegation, independent verification, bounded iterative collaboration, consensus evaluation | Decentralized autonomous coordination |
| EXT-004 | | | | Structured delegation contracts, persistent parent/child relationships, agent-specific IDs, artifact-reference communication, structured result schemas, completion criteria, aggregation/synthesis, conflicting findings, cancellation/recovery, capability/availability registry, communication audits, third-party agent interoperability | Unrestricted peer-to-peer task creation |
| EXT-005 | | Shared authoritative financial knowledge, approved investment profile, strategy/risk config, experiment/artifact registry, capability working-context isolation, centralized financial authorization | | Inherited restricted permissions, shared parent monetary budgets, delegated compute budgets, depth limits, centralized human approval across agents, multi-agent audit | Autonomous delegation of expanded permissions |
| EXT-006 | | Single-agent baseline evaluation, profile-specific scenarios, profile execution provenance, agent architecture regression testing, controlled user-approved capability additions | | Comparative single/multi-agent evaluation, cost/performance, financial correctness, authorization/safety, failure recovery tests, automated architecture optimization | Agent modification of production architecture |

Profiles are versioned configurations in one runtime, not separate agents. Switching cannot grant extra authority. Proposed profile inventory: data, quant, portfolio, risk, screening, tax, verification as modules mature; market intelligence/scenarios/optimization/discovery later; execution coordination with brokerage module. Hierarchical direction is not a selection of coordination mechanism. Future delegated permissions cannot exceed parent; reserve shared budgets against concurrent work and outstanding costs. Consensus is not independent financial evidence. Future generated capabilities/architecture optimization must respect user approval and exclusions; no self-modification or automatic installation. Evaluation thresholds deferred.

```mermaid
flowchart TD
  U[Authorized task] --> R[Capability routing]
  R --> A[Single logical agent runtime]
  A --> P[Versioned capability profiles]
  P --> G[Shared authorization and tool gateway]
  G --> F[Shared deterministic services and knowledge]
  A -. Future conditional evolution .-> M[Hierarchical multi-agent direction]
  M -. Coordination deferred .-> G
```

## 9. Cross-phase constraints and open decisions
- Single user; US equities/ETFs/cash initially; daily swing/position/long-term; individual taxable brokerage; no intraday. User-defined strategies initially; manual and scheduled deterministic screening in M6; independent agent screening later. No unapproved financial transactions.
- Local-first, provider-independent, Python/SQL and first-class R research; 20-year data target conditional on coverage/quality/cost/licensing; DuckDB/Parquet/SQLite selected, PostgreSQL when justified. Retain licensed history, protected records and research metadata/selective snapshots.
- $50–100 initial monthly operating budget, $2–5k hardware, 3-year TCO, later cost case-by-case.
- Initial agent regression tests distinct from future performance regression monitoring and multi-agent comparison; initial independent verification not independent agent critique.
- Phase 5 deterministic technology selection complete; LLM/agent framework, MCP, retrieval/embeddings deferred until deterministic development and validation. No vendor purchase authorized.
- Phase 6 deterministic authentication/security, credentials, information protection, authorization, testing/evaluation, emergency controls and financial correctness requirements approved; see EVALUATION.md. Agent-specific adversarial tests/evaluation, risk-based threat modeling and detailed agent security deferred until later agent planning.
- Stage 2: physical schemas, module/package boundaries, typed contracts, IPC, job state and concurrency, atomic publication/recovery, approval schemas and transaction reconciliation, configuration formats, deployment and benchmarks.
- Future: exact multi-agent coordination/delegation protocol and adoption thresholds, plugin lifecycle, external agent interfaces, local inference and generated-code isolation. Do not build prematurely.

## 10. Phase 5 checkpoint amendments (2026-12-11)

Approved Phase 5 selections are recorded in TECHNOLOGY_SELECTION.md; these refinements supersede only identified earlier requirements. Existing conceptual agent, tool and memory requirements retained for later module; deterministic orchestration and authority requirements remain intact.

- DEC-003 (priority clarification)/FIN-004: early narrow deterministic Schwab execution after research, minimal accounting, read-only connection, local simulation/shadow. No agent or full portfolio/tax dependency. Strategy-integrated manual initiation, qualified long-only whole-share day market/limit orders in regular session, exact individual or enumerated batch approval with expiry, revocation, single use and final validation. No blind replay; reconcile uncertain broker state. Lightweight simulation initial execution, comprehensive paper trading future. Schwab-py behind provider-independent adapter; manual Fidelity/Vanguard initially. Agent brokerage tools remain future, independent of early deterministic execution.
- ARCH-002/004/FIN-003: Mac Studio Max after Intel development; DuckDB and Parquet for canonical analytical datasets, SQLite for transactional state initially, PostgreSQL when justified; bounded local multiprocessing, workload priority, protected financial capacity, controlled writes and consistent dataset revision references. Exact resource controls and physical schemas Stage 2; financial monetary records exact decimal/fixed-point. Restic application-aware local backup and verified financial recovery; restore with live submissions disabled and old approvals invalidated, reconcile broker before explicit resumption. Time Machine complementary.
- FIN-001/004/005: shared versioned feature and metric definitions, hybrid native/adopted research computation and replaceable backtesting engines. R first-class research and optimization, registered independent workflows, existing R code prioritized, Posit snapshots. Qualified portable parameters/signals/targets permitted at initial execution, Python authoritative sizing/risk/order/authorization/reconciliation. Direct production invocation of R remains future; missing/stale/invalid R artifacts block affected proposals only. Model qualification, deployment approval and exact financial transaction authorization are separate. Preserve experiment/model/strategy/deployment/signal/order/fill lineage. Recalibration manual initially. No universal requirement to port research to Python. Defer indicator prioritization, the specific indicator inventory, caching, model and library selection, and tracking implementation to strategy R&D.
- ORCH-001–006 retained. Q5.5.1–5 approved: self-hosted Prefect and project-owned operational contracts, with domain authority independent. Exact physical design and qualification pending. Framework never owns authoritative financial records or authorizes transactions.

```mermaid
flowchart TD
  D[Licensed canonical datasets: Parquet and DuckDB] --> R[Python and independent R research]
  R --> Q[Qualified model and strategy evidence]
  Q --> P[Native Python or portable parameters/signals/targets]
  P --> V[Deterministic Python financial validation]
  V --> S[Local simulation and shadow]
  V --> A[Exact independent human authorization]
  A -->|Approved exact parameters| RV[Revalidate authorization and current financial state]
  A -->|Rejected, expired or revoked| X[Block and audit]
  RV -->|Invalid| X
  RV -->|Valid| C[Consume single-use authorization]
  C -->|Consumed| B[Schwab submission and reconciliation]
  C -->|Unavailable| X
  S --> F[Research feedback]
  B --> F
  F --> R
  B --> L[Authoritative SQLite financial records]
  L --> BK[Application-consistent Restic backup]
  D --> BK
```

Conceptual only; no physical implementation milestone approved.

## 11. Phase 5 completion architecture and sequencing (2026-12-11)

- DEC-028 applies across sections 3/4/6/7/8 and the initial-agent column of ORCH-001–006: those conceptual requirements remain for the later agent module. All detailed LLM/runtime/MCP/memory/retrieval/agent security/evaluation planning is deferred until the deterministic platform is developed and validated. No agent dependency in initial deterministic services; deterministic authorization, financial safety, monitoring and recovery still mandatory. The user approved Q5.7.1 future selection strategy only, not SDK or model adoption.
- ORCH-001–006: Prefect owns workflow operational state, scheduling and worker coordination; project owns financial calendar semantics, stable job IDs, resource/safety policies, durable domain checkpoints, recovery eligibility, integrated monitoring and domain outcomes. Cross-store commits are not atomic; physical recovery design Stage 2. Native retry/cancel cannot bypass protected domain policies. No dedicated second orchestration or observability engine initially.
- ARCH-005/FIN-001–005: Streamlit and Typer thin adapters over typed Python commands/queries with selective Pydantic validation; no mandatory HTTP API. Protected policies and credentials separate from ordinary Pydantic Settings/YAML/JSON. Plotly primary application charts, independent R/Python research; native exports and future Quarto candidate. Standard logging + structlog, independent audit, lightweight resource monitoring. See TECHNOLOGY_SELECTION.md for details.
- Preserve early narrow Schwab sequence, transaction-specific approval and reconciliation, independent financial ledger and R artifact qualification. Monitoring, recovery and testing progressive across all deterministic modules. Stage 1 Phase 6 deterministic security/testing complete (EVALUATION.md), Phase 7 deterministic roadmap next, Stage 2 detailed planning then Stage 3 implementation. Agent planning resumes after deterministic development and validation, not simply after Phase 7.

## 12. Phase 6 deterministic security and evaluation amendments (2026-12-11)

EVALUATION.md is authoritative for approved Phase 6 qualification and security requirements. The modular monolith, deterministic financial authority and first-class independent R research are unchanged. Physical packages, process boundaries, permission mechanisms and deployment design remain Stage 2.

- Q6.1: application-enforced capability boundaries; restrict component reads/writes and side effects through validated financial services. Ingestion cannot modify ledger or submit orders; research cannot access broker credentials or mutate authoritative financial records; UI/CLI and Prefect cannot bypass authorization; backup/recovery cannot submit live orders. Logical boundaries are not a same-OS-user security sandbox. Baseline security initially; risk-based threat modeling deferred to agent design.
- Q6.2: routine local OS authentication plus additional authentication for sensitive operations, including protected policy changes, live authorization and trading resumption after restoration. Managed credentials with conditional Keychain/keyring, renewal, expiry/revocation and fail-closed affected operations. Uniform protection; no PII/NPI/secrets in operational logs. Separate protected financial audit and ledger from operational telemetry; no mandatory classification policy engine.
- Q6.3: persistent exact order proposals, individual or enumerated batch approval, final independent revalidation of risk and current state, single-use expiring approvals, reconciliation. Configurable rule-based risk limits; persistent manual and automatic trading suspension on critical integrity/reconciliation, uncertain submission, credential failure or restoration. Reconcile and explicitly approve resumption. Continue monitoring outstanding orders; no blind replay, automatic cancellation/liquidation or standing authorization. Numerical thresholds unapproved.
- Q6.5–6: reference/lifecycle financial validation, lightweight domain precision conventions, structured strategy research, artifact lineage and progressive simulation/shadow/deployment qualification. Deployment approval is not transaction authorization. Portable qualified R artifacts are inputs only. Core remains independent of optional R runtime and orchestration.
- Q6.7–10: basic application tests with targeted reporting validation; scenario-based recovery and targeted monitoring; application-consistent encrypted backup/restoration with dataset-specific schedules; Intel basic performance and Mac Studio workload benchmarks; risk-based test coverage and basic milestone acceptance with mandatory domain safeguards. Restore with execution disabled, invalidate prior approvals, reconcile and explicitly resume. No new services or technology dependencies implied.
- Detailed LLM/agent/MCP/memory/retrieval/embedding design, agent threat modeling and agent-specific evaluation remain deferred until deterministic platform development and validation (DEC-028). Existing conceptual agent capability, safety and memory requirements are retained for later, not narrowed by initial deterministic security choices.

## Phase 7 roadmap amendment (2026-12-13)
See PLANS.md for M0–M10 dependency graph and progressive shared controls. No material change to modular monolith or deterministic authority. M5 automated proposal generation never authorizes live submission; M6 quantitative scheduled screening; M8 deterministic coordination/manual capital allocation and aggregate exposure, without comprehensive risk engine or combined strategy backtests. M8 minimum shared accounting/attribution interfaces to be checked in Stage 2. Dashboard minimal and progressive; M1–M2 developer/code-first. Acquisition independent; plan migration after purchase. Stage 2 physical design and detailed M0/M1 plans precede separate implementation approval; agent dependencies remain deferred.
