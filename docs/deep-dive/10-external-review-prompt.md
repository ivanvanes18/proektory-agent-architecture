# External Review Prompt

Use this prompt with another engineer/architect/AI agent to get a structured review.

```text
You are reviewing the architecture of Proektory, a Django/Telegram product service for project-estimate document workflows. The system uses an internal AI executor called Makar, running as a Hermes Agent profile, to perform operator-like tasks using skills such as smeta-vor-humanizer.

Read the repository documentation first, especially:

- README.md
- docs/architecture/current-state.md
- docs/architecture/target-architecture.md
- docs/deep-dive/00-executive-brief-for-reviewers.md
- docs/deep-dive/02-hard-problems-and-failures.md
- docs/deep-dive/03-unknowns-and-open-questions.md
- docs/deep-dive/05-architecture-options-matrix.md
- docs/deep-dive/09-draft-contracts.md
- docs/source-project-docs/HERMES_SKILL_INTEGRATION_PLAN.md
- docs/source-project-docs/docs__plans__PROEKTORY_MODULE_ARCHITECTURE.md

Please produce a pragmatic engineering review with:

1. Verdict: is the architecture direction sound?
2. Blockers before closed beta.
3. Security risks, especially prompt injection and tool access.
4. Reliability risks: timeouts, retries, job locking, duplicate delivery.
5. Whether direct public Makar bot should be rejected or reconsidered.
6. Whether bounded protocol or executable skill action is the better next step.
7. Minimum implementation slice for first test users.
8. Suggested data model / state machine corrections.
9. Observability and audit requirements.
10. Concrete acceptance criteria for a working VOR contour.

Be direct. Do not assume the AI agent is reliable unless the contract and tests prove it. Separate product UX, backend workflow, agent execution, skill logic, artifact rendering, and quality control.
```

## Expected review shape

```text
Verdict:
Blockers:
Risks:
Recommended architecture:
Rejected architecture:
Minimum next slice:
Acceptance criteria:
Open questions:
```
