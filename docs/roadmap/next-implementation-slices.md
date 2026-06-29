# Next Implementation Slices

## Slice 1 — Stabilize current bounded Makar executor

Goal: make the current working VOR path explicit and auditable.

Tasks:

- Add explicit action registry entry `work_volume.prepare_vor`.
- Mark mode as `hermes_bounded_rows`.
- Add strict schema validation for Makar response.
- Add `needs_review` to protocol.
- Fix telemetry engine labels.
- Add DB job locking (`select_for_update`, `locked_at`, `locked_by`).
- Move job processing out of Telegram runtime into worker command/process.
- Add profile-level `SOUL.md`/`AGENTS.md` for Makar.

Acceptance:

```text
real XLSX → job locked → Makar called → artifact generated → QC pass → delivered → telemetry correct
```

## Slice 2 — Executable skill action

Goal: make `smeta-vor-humanizer` expose a canonical action runner.

Interface:

```bash
prepare_vor.py --input input.xlsx --output-dir output --json
```

Output:

```json
{
  "status": "ok|needs_review|error",
  "artifact_path": "...xlsx",
  "rows_processed": 23,
  "warnings": [],
  "checks_passed": [],
  "checks_failed": []
}
```

## Slice 3 — Production hardening

- Sandbox Makar with Docker/VM/separate OS user.
- Use Celery/RQ/Temporal-style queue if user volume grows.
- Use Hermes API Runs for progress/approval if needed.
- Add admin review queue.
- Add observability dashboard.
- Add retry policy and dead-letter queue.

## Slice 4 — Internal operator console

Optional but useful:

- Makar internal Telegram bot or Django admin panel.
- Admin-only access.
- Queue/job/QC/retry buttons.
- No client direct access.
