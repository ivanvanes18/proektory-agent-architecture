# Draft Contracts — actions, artifacts, schemas

This is a proposed contract layer. It is not yet guaranteed implemented exactly this way.

## CapabilityDefinition

```yaml
name: work_volume.prepare_vor
title: Prepare VOR import workbook
module: work_volume_translation
executor: makar
mode: hermes_bounded_rows | skill_action_runner
skills:
  - smeta-vor-humanizer
input_schema: WorkVolumePrepareInput
output_schema: WorkVolumePrepareResult
timeout_seconds: 180
requires_human_review_on:
  - low_confidence
  - schema_invalid
  - quality_gate_fail
  - prompt_injection_detected
  - worker_timeout
```

## WorkVolumePrepareInput — bounded rows mode

```json
{
  "job_id": 123,
  "request_id": 456,
  "source_file": {
    "path": "/safe/workspace/input.xlsx",
    "sha256": "...",
    "original_name": "source.xlsx"
  },
  "rows": [
    {
      "source_row": 18,
      "number": "1",
      "name": "raw row text",
      "unit": "шт",
      "quantity": "2"
    }
  ],
  "policy": {
    "no_smeta_expertise": true,
    "preserve_unit_quantity": true,
    "action_prefix_required": true,
    "warnings_required_for_low_confidence": true
  }
}
```

## WorkVolumePrepareResult — bounded rows mode

```json
{
  "status": "ok|needs_review|error",
  "engine": "hermes_bounded_rows",
  "source_summary": "short factual summary",
  "rows": [
    {
      "source_row": 18,
      "normalized_name": "Устройство ...",
      "confidence": "high|medium|low",
      "warning": ""
    }
  ],
  "warnings": [],
  "error": ""
}
```

Validation requirements:

- `status` required.
- If `status=ok`, `rows` required and non-empty.
- `source_row` must match input work rows exactly unless explicit skipped rows are returned.
- Duplicate `source_row` forbidden.
- Unknown work rows missing from output cause `needs_review`/error.
- `normalized_name` must be non-empty.
- Low confidence must include warning.

## Skill action runner mode

Command:

```bash
prepare_vor.py \
  --input /safe/workspace/input.xlsx \
  --output-dir /safe/workspace/output \
  --json
```

Result:

```json
{
  "status": "ok|needs_review|error",
  "engine": "smeta-vor-humanizer.prepare_vor",
  "artifact_path": "/safe/workspace/output/result.xlsx",
  "sidecar_path": "/safe/workspace/output/result.json",
  "rows_processed": 23,
  "warnings": [],
  "checks_passed": ["workbook_opened", "quality_gate_passed"],
  "checks_failed": [],
  "error": ""
}
```

Validation requirements:

- `artifact_path` must be inside output dir.
- Artifact extension must be `.xlsx`.
- Workbook must open.
- Product quality gate still runs after action result.
- `status=ok` is not trusted until backend QC passes.

## Job state machine

```text
created
  → awaiting_file
  → precheck_running
  → offer_created
  → payment_pending/free_access_granted
  → generation_queued
  → worker_running
  → qc_checking
  → ready_to_deliver | needs_human_review | failed
  → delivered
```

## Failure result format

```json
{
  "status": "needs_review",
  "error_code": "quality_gate_failed|worker_timeout|schema_invalid|prompt_injection_detected",
  "safe_user_message": "Файл отправлен на ручную проверку.",
  "admin_message": "Detailed reason without secrets",
  "retryable": true
}
```

## Public UX rule

The public client must not see:

- “Макар”;
- Hermes profile names;
- skill names;
- raw prompt text;
- internal file paths;
- stack traces.

The public client can see:

- status;
- approximate stage;
- result file;
- warning that manual review is needed.
