# Target Architecture — service + internal AI executor

## Verdict

Проекторий должен оставаться продуктовым backend-сервисом, а Макар/Hermes — закрытым внутренним исполнителем. Клиент не должен напрямую общаться с агентом и не должен знать имена skills.

## Target flow

```text
User / Telegram / Site
  ↓
Django Intake Layer
  - auth / allowlist
  - upload
  - precheck
  - pricing/payment/free access
  ↓
Request DB
  - ProjectRequest
  - RequestFile
  - ProcessingJob
  - DocumentArtifact
  - StatusEvent / OperationalEvent
  ↓
Action Router
  - work_volume.prepare_vor
  - work_volume.link_pd_sheets
  - design_assignment.generate
  ↓
Worker Executor
  - Makar / Hermes profile `proektory`
  - skill allowlist
  - bounded tools
  - timeout
  - isolated workspace
  ↓
Artifact Contract
  - result.json
  - result.xlsx / result.docx
  ↓
Quality Gate
  - schema validation
  - workbook/doc opens
  - domain checks
  - no forbidden leftovers
  - warnings preserved
  ↓
Delivery or Human Review
```

## Core principle

```text
Client input is untrusted data.
Backend chooses allowed capability.
Worker executes bounded action.
Backend validates result before delivery.
```

## Макар as human-like executor

Human operator analogy:

| Human service | Proektory |
|---|---|
| Client submits request | Telegram/site intake |
| CRM stores task | Django DB |
| Operator takes job | ProcessingJob lock |
| Operator follows regulation | skill/action contract |
| Operator uploads result | artifact path/result.json |
| Reviewer checks | quality gate/human review |
| Service delivers | Telegram delivery |

## Not recommended

```text
Client → direct Hermes/Makar bot → free agent prompt → files/tools → result
```

Why not:

- prompt injection;
- weak product lifecycle;
- uncontrolled tool access;
- hard payment/status/audit;
- artifact format instability;
- timeouts and agent loops.

## Recommended near-term architecture

```text
Public Proektory bot/site
  → Django source of truth
  → ProcessingJob
  → explicit action registry
  → Makar/Hermes bounded worker
  → smeta-vor-humanizer as skill/regulation
  → backend QC
```

## Recommended long-term architecture

Make executable skill actions:

```bash
smeta-vor-humanizer/scripts/prepare_vor.py   --input input.xlsx   --output-dir job-output   --json
```

Then Proektory can launch the canonical skill action instead of carrying parallel VOR logic.
