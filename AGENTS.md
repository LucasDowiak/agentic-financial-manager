# Project Instructions

## Objective
Develop a modular, testable, production-ready local-first financial platform that evolves to include an AI agent. Deterministic financial services retain authority over financial calculations and records. Trade execution requires explicit human approval. Complete and validate the deterministic platform before resuming detailed LLM/agent planning.

## Source of Truth
Before beginning implementation, review:
- docs/GOALS_AND_CAPABILITIES.md
- docs/REQUIREMENTS.md
- docs/DATA_ARCHITECTURE.md
- docs/ARCHITECTURE.md
- docs/TECHNOLOGY_SELECTION.md
- docs/TECHNOLOGY_EVALUATIONS.md
- docs/PHASE5_COMPLETION.md
- docs/DECISIONS.md
- docs/PLANS.md
- docs/PHASE7_DECISIONS.md
- docs/EVALUATION.md
- docs/DOCUMENT_INDEX.md
- docs/PROJECT_STATUS.md
- docs/HANDOFF.md

## Engineering Standards
- Use Python as the primary application language and explicit type annotations.
- Use SQL as the primary query language and R as a first-class research and optimization language. Reuse existing R research where appropriate; use date-pinned Posit Public Package Manager CRAN snapshots. Qualified portable R-generated parameters, signals and targets may support initial execution; direct production invocation of R models remains future. Python financial services remain independent of R.
- Separate model inference, orchestration, tools, persistence, and application interfaces. No LLM or agent dependency in deterministic services.
- Avoid hardcoded configuration. Never commit credentials or API keys. Provide appropriate structured logging and error handling. Exclude all PII, NPI and credentials from operational logs; use permitted safe fields rather than a classification policy engine.
- Preserve authoritative financial state and financial audit separately from operational telemetry. Enforce exact transaction-specific human authorization, revalidation and reconciliation through independent services. Apply configurable pre-trade controls, staged approval, persistent manual/automatic suspension and safe recovery as defined in EVALUATION.md.
- Use application-enforced, capability-based boundaries, baseline security checks, hybrid authentication, managed credential lifecycle and uniform protection. Logical boundaries are not OS sandboxes. Risk-based threat modeling deferred until agent workflow design; risk-based test coverage is required now.

## Development Workflow
- Finish deterministic source-of-truth Markdown files before moving on to milestone implementation. Unfinished Markdown files have a parenthetical (TODO). Agent-specific planning intentionally deferred, not a blocker for deterministic implementation.
- Stage 2 hybrid planning first: overall physical architecture and detailed M0–M1, then progressive later milestone plans. No implementation before explicit Stage 3 authorization.
- Implement only explicitly authorized milestones; independent work may overlap only within authorized scope. Obtain human acceptance and approval before progression. Delegate routine technical decisions within approved boundaries; escalate material architecture, new technology, scope and financial/security policy changes.
- Write unit and integration tests. Run relevant tests before completing a milestone. Follow EVALUATION.md for mandatory financial/data/research/security/recovery qualification; basic general application testing and flexible coverage elsewhere. No arbitrary coverage target.
- Use basic performance measurements on Intel Macs; workload-based benchmarks on Mac Studio. Prior numerical targets remain provisional until representative Mac Studio measurements establish binding targets.
- Update PLANS.md with implementation progress. Record architectural changes in DECISIONS.md.

## Definition of Done
- Basic acceptance: approved requirements and applicable acceptance criteria are satisfied; relevant tests pass; manually review the milestone.
- Mandatory domain tests and qualification remain required where applicable, including deterministic financial correctness, data/provider suitability, security, authorization, and recovery. Unknown mandatory qualification is not pass; do not enable affected operations on failure. Separate deployment approval from exact transaction approval. No formal additional release certification process is initially required.
- Documentation reflects the implementation; include structured qualification evidence, usage/configuration, limitations/technical debt, effort/expenditure and applicable recovery instructions. Explicit human milestone acceptance required.
- Agent evaluations meet defined thresholds only for later agent milestones after agent-specific planning; not a deterministic milestone prerequisite.

## Phase 5–7 completion guardrails
Stage 1 Phases 1–7 requirements resolved for deterministic scope; final checkpoint approval and Stage 2 authorization pending. Follow PLANS.md and HANDOFF.md. Mac Studio acquisition is independent of milestone progression; plan migration after acquisition. Minimal progressive UI; developer/code-first M1–M2. Q5.7.1 future provider selection strategy approved, Q5.7.2 onward and Q5.8 deferred, agent-specific Phase 6 deferred. Do not implement LLM/MCP/agent/memory dependencies before deterministic platform developed and validated and later planning approved. Review TECHNOLOGY_SELECTION.md and TECHNOLOGY_EVALUATIONS.md; use approved choices, not candidate lists as dependency mandates. EVALUATION.md defines approved qualification requirements, not executed tests or detailed physical design. Defer indicator prioritization, specific inventory, caching, strategy-specific models, backtesting packages and experiment tracking framework selection until strategy R&D. Keep deterministic services independent of orchestration, agent and optional R runtime; qualified R artifacts are inputs, never financial authorization. Early narrow Schwab execution does not bypass exact individual/enumerated batch human authorization, revalidation or reconciliation. Do not implement until Stage 2 planning is approved and Stage 3 milestone authorization is explicit. No purchases, subscriptions or live trades authorized.
