
# Project Instructions

## Objective
Develop a modular, testable, production-ready local-first financial platform that evolves to include an AI agent. Deterministic financial services retain authority over financial calculations and records. Trade execution requires explicit human approval.

## Source of Truth
Before beginning implementation, review:
- docs/GOALS_AND_CAPABILITIES.md
- docs/REQUIREMENTS.md
- docs/DATA_ARCHITECTURE.md
- docs/ARCHITECTURE.md
- docs/TECHNOLOGY_SELECTION.md (TODO)
- docs/DECISIONS.md
- docs/PLANS.md (TODO)
- docs/EVALUATION.md (TODO)
- docs/DOCUMENT_INDEX.md
- docs/PROJECT_STATUS.md
- docs/HANDOFF.md

## Engineering Standards
- Use Python as the primary application language and use explicit type annotations.
- Use SQL as the primary query language and R for supplemental statistical research. Direct production invocation of R models is a future capability.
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
