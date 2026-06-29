# Architecture Options Matrix

## Option 1 — Direct public Makar bot

```text
Client → Makar Telegram bot → Hermes agent → skill → artifact
```

### Pros

- Fastest to prototype.
- Feels close to “agent as human executor”.
- Buttons can guide user input.

### Cons

- Weak product lifecycle.
- Hard payment/status/audit.
- Client too close to raw agent runtime.
- Prompt injection risk.
- Tool exposure risk.
- Artifact/QC enforcement harder.
- Would require custom Hermes gateway/product state anyway.

### Verdict

Reject as main product path. Allow only closed internal experiments.

## Option 2 — Django backend + Hermes bounded worker

```text
Client → Proektory bot/site → Django job → compact JSON → Makar → semantic decisions → Django render/QC
```

### Pros

- Currently most stable.
- Fast enough.
- Backend controls artifact, QC, statuses.
- Agent handles semantic naming where useful.
- Easier to test.

### Cons

- Risk of duplicated logic between skill and Django.
- Philosophically less “agent does the whole job”.
- Requires strict documentation to prevent drift.

### Verdict

Best near-term path for MVP/testers.

## Option 3 — Django backend + executable skill action

```text
Client → Django job → smeta-vor-humanizer prepare_vor action → artifact → QC
```

### Pros

- Cleanest canonical skill execution.
- Less drift between project and skill.
- Stable interface.
- Agent can own orchestration around action if needed.

### Cons

- Requires designing and maintaining action runner.
- More engineering upfront.
- Need versioning/package discipline.

### Verdict

Best long-term path.

## Option 4 — Hermes API Runs as worker backend

```text
Django → Hermes API /v1/runs → events/progress → result
```

### Pros

- Better progress and cancellation.
- Built-in run status.
- Better for dashboards.

### Cons

- API server has broad tool access if exposed incorrectly.
- Non-image file upload limitation means file paths/storage still needed.
- More infrastructure.

### Verdict

Good after MVP when progress/observability matter.

## Option 5 — Internal Makar operator console

```text
Admin/Ivan → Makar internal bot/admin → queue/job/run/review actions
```

### Pros

- Useful for debugging and operations.
- Matches human operator mental model.
- Does not expose agent to clients.

### Cons

- Additional interface to maintain.
- Must enforce admin-only boundary.

### Verdict

Recommended as internal ops layer, not public product.
