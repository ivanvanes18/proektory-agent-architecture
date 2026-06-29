# Makar Operational Telemetry Implementation Plan

> **For Hermes:** Use this plan as the product architecture source before implementing Makar error/statistics tracking.

**Goal:** make Макар a strict product-contour executor while collecting useful operational statistics about repeatable input/file failures without letting those failures mutate runtime behavior.

**Architecture:** Макар remains stateless and read-only. The product backend, not Макар, owns telemetry: it records normalized events, aggregates recurring patterns, exposes operator/admin summaries, and routes high-frequency issues into reviewed workflow-improvement proposals. Customer-request processing must never write skills or memory.

**Tech Stack:** Django 5.2, existing `ProcessingJob` / `GenerationRun`, PostgreSQL/SQLite, Django Admin, Telegram admin commands later.

---

## Product verdict

Макар is not a personal assistant.
Макар is a back-office production worker inside Proektory.
He has no public identity, no chat relationship with users, and no right to adapt the service after a customer file.

Correct mental model:

```text
Telegram/client
  -> Proektory product backend
  -> queue/job
  -> Макар executes one capability under a fixed runtime contract
  -> backend validates result
  -> backend records telemetry
  -> operator/admin reviews aggregate patterns
  -> workflow change only via approved release
```

Bad model:

```text
client file -> Макар learns -> skill changes -> next clients get different behavior
```

That model is a quality death spiral.

---

## Boundary: who owns what

| Layer | Owns | Must not own |
|---|---|---|
| Макар | Execute one narrow capability; return JSON/artifact/warnings | Memory, learning, skill edits, product decisions, user communication |
| Product backend | Job lifecycle, validation, telemetry capture, user-facing messages | Free-form AI behavior changes |
| Quality gate | Deterministic pass/warn/fail classification | Silent rewriting of meaning |
| Operator/admin | Review repeatable issues and approve workflow changes | Per-request hidden improvisation |
| Skill/workflow repo | Versioned behavior contract with tests | Customer-data-driven mutation |

---

## Telemetry policy

Telemetry is allowed because it is product observability, not agent memory.

Allowed telemetry:

- file format and parseability;
- row/section counts;
- detected issue codes;
- quality gate status;
- warnings categories;
- worker timeout/error class;
- anonymized normalized examples when safe;
- aggregate counts and trends.

Not allowed telemetry:

- customer secrets;
- raw uploaded files copied into memory/skills;
- personal/client details unless needed in request records;
- behavior changes made automatically from telemetry;
- skill edits from customer-request path.

---

## Issue taxonomy v1

Use stable machine-readable codes. Human text can change; codes should not.

### Intake / file issues

- `unsupported_file_type`
- `file_not_readable`
- `workbook_no_supported_sheet`
- `empty_work_volume`
- `too_many_rows_manual_estimate`
- `merged_cells_blocking_parse`
- `hidden_or_filtered_rows_detected`

### Structure issues

- `sections_missing`
- `section_structure_lost`
- `ambiguous_section_header`
- `no_position_numbers`
- `duplicate_position_numbers`

### Content issues

- `raw_norm_text_leftover`
- `raw_resource_text_leftover`
- `material_without_work_context`
- `equipment_without_install_context`
- `negative_quantity`
- `zero_quantity`
- `unit_missing`
- `quantity_missing`
- `unrecognized_additive_row`

### PD linking issues

- `pd_index_missing`
- `pd_sheet_unmatched`
- `pd_sheet_ambiguous`
- `pd_reference_not_source_backed`

### Worker/runtime issues

- `worker_timeout`
- `worker_invalid_json`
- `worker_output_missing`
- `worker_skill_mutation_blocked`
- `quality_gate_failed`

---

## Data model v1

Add a separate telemetry model. Do not overload `ProcessingJob.error_message`.

Suggested model:

```python
class OperationalEvent(TimestampedModel):
    class Severity(models.TextChoices):
        INFO = 'info', 'Info'
        WARNING = 'warning', 'Warning'
        ERROR = 'error', 'Error'
        BLOCKER = 'blocker', 'Blocker'

    class Source(models.TextChoices):
        PRECHECK = 'precheck', 'Precheck'
        WORKER = 'worker', 'Worker'
        QUALITY_GATE = 'quality_gate', 'Quality gate'
        DELIVERY = 'delivery', 'Delivery'
        OPERATOR = 'operator', 'Operator'

    request = models.ForeignKey(ProjectRequest, on_delete=models.CASCADE, related_name='operational_events')
    job = models.ForeignKey(ProcessingJob, null=True, blank=True, on_delete=models.SET_NULL, related_name='operational_events')
    generation_run = models.ForeignKey(GenerationRun, null=True, blank=True, on_delete=models.SET_NULL, related_name='operational_events')
    module_type = models.CharField(max_length=64)
    capability = models.CharField(max_length=128, blank=True)
    source = models.CharField(max_length=32, choices=Source.choices)
    code = models.CharField(max_length=96, db_index=True)
    severity = models.CharField(max_length=16, choices=Severity.choices)
    message = models.TextField(blank=True)
    payload = models.JSONField(default=dict, blank=True)
    fingerprint = models.CharField(max_length=128, db_index=True)
    safe_example = models.TextField(blank=True)
```

Fingerprint rule:

```text
module_type + source + code + normalized_context
```

Do not include raw client names, addresses, phone numbers, emails, object names, or full row text in fingerprint.

---

## Aggregation model v1

Add a daily or rolling aggregate table later if raw events grow.

MVP can query raw events directly:

```text
count by code, severity, module_type, last 7/30 days
top fingerprints
top user-facing preventable issues
worker timeout rate
quality gate fail rate
```

After MVP:

```python
class OperationalIssueAggregate(TimestampedModel):
    module_type
    code
    fingerprint
    first_seen_at
    last_seen_at
    occurrences
    affected_requests
    status: observed | reviewing | accepted | fixed | ignored
    operator_note
```

---

## User-facing prevention loop

Telemetry should produce better intake instructions, not automatic skill mutation.

Examples:

| Repeated event | User-facing prevention |
|---|---|
| `unsupported_file_type` | Say accepted formats before upload: `.xlsx`; not screenshot/PDF unless PDF parser is ready |
| `file_not_readable` | Ask for original Excel export, not copied table/photo |
| `sections_missing` | Tell user sections should remain in source workbook if they want structured output |
| `pd_index_missing` | For PD linking, ask for PD sheet index/list; do not guess sheet numbers |
| `material_without_work_context` | Ask for ВОР/ЛСР with works, not only resource list |
| `too_many_rows_manual_estimate` | Tell large files go to manual estimate/review |

This belongs in Telegram UI copy and admin recommendations, not in Makar's memory.

---

## Workflow improvement gate

A pattern becomes a candidate for workflow change only if:

1. same `code` + similar `fingerprint` appears in at least N independent requests/tests;
2. operator marks it as real, not bad input/noise;
3. there is a safe regression fixture;
4. proposed behavior does not violate source-backed/no-guessing rules;
5. Ivan/Reina approve;
6. tests pass;
7. change is committed.

Suggested default threshold for early beta:

```text
N = 3 independent occurrences within 30 days
```

For severe blockers:

```text
N = 1 can create an incident, but still not automatic skill mutation
```

---

## Implementation tasks

### Task 1: Add OperationalEvent model

**Objective:** store normalized product telemetry.

**Files:**
- Modify: `core/models.py`
- Create migration: `core/migrations/0004_operationalevent.py`
- Modify: `core/admin.py`
- Test: `core/tests.py`

Acceptance:

- model has request/job/run links;
- code/severity/source/fingerprint/payload fields exist;
- admin can filter by code/severity/source/module_type;
- migration passes.

### Task 2: Add telemetry service

**Objective:** centralize event creation and fingerprint sanitization.

**Files:**
- Create: `core/operational_events.py`
- Test: `core/tests.py`

Functions:

```python
record_operational_event(...)
fingerprint_event(...)
redact_safe_example(...)
```

Acceptance:

- same issue generates stable fingerprint;
- obvious emails/phones are redacted from safe examples;
- empty/unknown context still records safely.

### Task 3: Emit precheck events

**Objective:** capture file/intake problems before worker execution.

**Files:**
- Modify: `core/precheck.py` or workflow layer using precheck result
- Test: `core/tests.py` / `bot/tests.py`

Acceptance:

- unsupported/unreadable/large files create events;
- events do not block existing flow beyond current logic.

### Task 4: Emit worker/runtime events

**Objective:** capture timeouts, invalid JSON, missing output, skill mutation attempts.

**Files:**
- Modify: `core/workers/hermes.py` or caller layer `core/work_volume.py`
- Modify: `core/work_volume_processor.py`
- Test: `core/tests.py`

Acceptance:

- `worker_timeout` recorded;
- `worker_invalid_json` recorded;
- `worker_skill_mutation_blocked` recorded;
- event links to request/job when available.

### Task 5: Emit quality gate events

**Objective:** capture semantic output problems and warnings.

**Files:**
- Modify: `core/quality_gates.py` and/or `core/work_volume_processor.py`
- Test: `core/tests.py`

Acceptance:

- failed quality gate records one event per issue code;
- warning-only gate records warnings with severity `warning`;
- events do not include raw confidential payload by default.

### Task 6: Add admin statistics view/search

**Objective:** let operator see repeated failures.

**Files:**
- Modify: `core/admin.py`
- Optional later: custom admin view or management command

MVP admin:

- list `OperationalEvent`;
- filters by module/source/code/severity;
- search by code/fingerprint/request id;
- readonly payload.

### Task 7: Add Telegram admin summary command

**Objective:** quick operational digest for Ivan/Reina.

**Files:**
- Modify: `bot/management/commands/runbot.py`
- Test: `bot/tests.py`

Command:

```text
/admin_vor_stats 7d
```

Output:

```text
ВОР за 7 дней:
- worker_timeout: 4
- raw_norm_text_leftover: 3
- pd_index_missing: 2
- quality_gate_failed: 2
```

### Task 8: Add improvement proposal report

**Objective:** separate statistics from behavior changes.

**Files:**
- Create management command: `core/management/commands/propose_workflow_improvements.py`
- Test: `core/tests.py`

Output:

```text
Candidates above threshold:
- code: raw_resource_text_leftover
- occurrences: 5
- examples: redacted safe snippets
- proposed action: create regression fixture / review skill change
```

No automatic skill edits.

---

## What needs Ivan's attention

1. Confirm threshold: default `3 independent occurrences / 30 days` for workflow-change candidate.
2. Confirm whether Telegram admin command `/admin_vor_stats` is needed in MVP, or Django Admin is enough for first slice.
3. Confirm retention policy for raw telemetry payloads: default keep operational events indefinitely, but only sanitized payloads.

## Agent-owned implementation

- Django model/migration;
- telemetry service;
- integration with precheck/worker/quality gate;
- admin list/filter;
- tests;
- progress docs;
- commits.

---

## Non-goals

- No automatic skill updates.
- No per-customer memory.
- No external user-facing Макар chat.
- No storage of raw files in telemetry events.
- No professional approval/expertise automation.

---

## Acceptance criteria

- Макар remains stateless and read-only.
- Every failed/needs-review VOR job records normalized operational events.
- Repeated issue statistics are visible to admins/operators.
- A single customer request cannot mutate skill/workflow behavior.
- Any workflow change requires explicit reviewed release path.
