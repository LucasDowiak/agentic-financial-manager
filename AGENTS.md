
# Project Instructions

## Objective
Develop a modular, testable, production-ready local-first financial platform that evolves to include an AI agent. Deterministic financial services retain authority over financial calculations and records. Trade execution requires explicit human approval.

## Source of Truth
Before beginning implementation, review:
- docs/GOALS_AND_CAPABILITIES.md
- docs/REQUIREMENTS.md
- docs/DATA_ARCHITECTURE.md
- docs/ARCHITECTURE.md
- docs/TECHNOLOGY_SELECTION.md (TODO: Phase 5 in progress)
- docs/TECHNOLOGY_EVALUATIONS.md (TODO: Phase 5 in progress)
- docs/DECISIONS.md
- docs/PLANS.md (TODO)
- docs/EVALUATION.md (TODO)
- docs/DOCUMENT_INDEX.md
- docs/PROJECT_STATUS.md
- docs/HANDOFF.md

## Engineering Standards
- Use Python as the primary application language and use explicit type annotations.
- Use SQL as the primary query language and R as a first-class research and optimization language. Reuse existing R research where appropriate; use date-pinned Posit Public Package Manager CRAN snapshots. Qualified portable R-generated parameters, signals and targets may support initial execution; direct production invocation of R models remains future. Python financial services remain independent of R.
- Separate model inference, orchestration, tools, persistence, and application interfaces.
- Avoid hardcoded configuration.
- Never commit credentials or API keys.
- Provide appropriate logging and error handling.

## Development Workflow
- Finish all source of truth markdown files before moving
  on to milestone implementation. Unfinished markdown files
  have a parenthetical (TODO).
- Implement one approved milestone at a time.
- Do not implement unapproved architectural changes.
- Write unit and integration tests.
- Run relevant tests before completing a milestone.
- Update PLANS.md with implementation progress.
- Record architectural changes in DECISIONS.md.

## Definition of Done
- Acceptance criteria are satisfied.
- Relevant software tests pass.
- Agent evaluations meet defined thresholds.
- Documentation reflects the implementation.

## Phase 5 checkpoint guardrails

Planning remains Stage 1. Q5.1–4 resolved; resume Q5.5.1, unanswered. Review TECHNOLOGY_SELECTION.md and TECHNOLOGY_EVALUATIONS.md; use approved choices, not candidate lists as dependency mandates. Defer indicator prioritization, the specific indicator inventory, caching, strategy-specific models, backtesting packages and experiment tracking framework selection until strategy R&D. Keep deterministic financial services independent of orchestration, agent and optional R runtime; qualified R artifacts are inputs, never financial authorization. Early narrow Schwab execution does not bypass exact individual/enumerated batch human authorization, revalidation or reconciliation. Do not implement until remaining planning phases and Stage 2 milestones are approved.
