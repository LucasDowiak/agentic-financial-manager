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
- docs/PLANS.md (TODO)
- docs/EVALUATION.md (TODO)
- docs/DOCUMENT_INDEX.md
- docs/PROJECT_STATUS.md
- docs/HANDOFF.md

## Engineering Standards
- Use Python as the primary application language and explicit type annotations.
- Use SQL as the primary query language and R as a first-class research and optimization language. Reuse existing R research where appropriate; use date-pinned Posit Public Package Manager CRAN snapshots. Qualified portable R-generated parameters, signals and targets may support initial execution; direct production invocation of R models remains future. Python financial services remain independent of R.
- Separate model inference, orchestration, tools, persistence, and application interfaces. No LLM or agent dependency in deterministic services.
- Avoid hardcoded configuration. Never commit credentials or API keys. Provide appropriate structured logging and error handling.
- Preserve authoritative financial state and financial audit separately from operational telemetry. Enforce exact transaction-specific human authorization, revalidation and reconciliation through independent services.

## Development Workflow
- Finish deterministic source-of-truth Markdown files before moving on to milestone implementation. Unfinished Markdown files have a parenthetical (TODO). Agent-specific planning intentionally deferred, not a blocker for deterministic implementation.
- Implement one approved milestone at a time. Do not implement unapproved architectural changes.
- Write unit and integration tests. Run relevant tests before completing a milestone.
- Update PLANS.md with implementation progress. Record architectural changes in DECISIONS.md.

## Definition of Done
- Acceptance criteria are satisfied.
- Relevant software tests pass, including deterministic financial correctness, security and reliability where applicable.
- Documentation reflects the implementation.
- Agent evaluations meet defined thresholds only for later agent milestones after agent-specific planning; not a deterministic milestone prerequisite.

## Phase 5 completion guardrails
Planning remains Stage 1. Phase 5 complete for deterministic scope; resume Phase 6 deterministic security/testing/evaluation. Q5.7.1 future provider selection strategy approved, Q5.7.2 onward and Q5.8 deferred, agent-specific Phase 6 deferred. Do not implement LLM/MCP/agent/memory dependencies before deterministic platform developed and validated and later planning approved. Review TECHNOLOGY_SELECTION.md and TECHNOLOGY_EVALUATIONS.md; use approved choices, not candidate lists as dependency mandates. Defer indicator prioritization, specific inventory, caching, strategy-specific models, backtesting packages and experiment tracking framework selection until strategy R&D. Keep deterministic services independent of orchestration, agent and optional R runtime; qualified R artifacts are inputs, never financial authorization. Early narrow Schwab execution does not bypass exact individual/enumerated batch human authorization, revalidation or reconciliation. Do not implement until remaining deterministic planning phases and Stage 2 milestones are approved.
