# Current Code Evidence Matrix

This file maps architecture claims to live project components as of the public documentation snapshot. It intentionally avoids copying source code; it names components and responsibilities.

## Product shell

| Claim | Evidence / component | Notes |
|---|---|---|
| Django owns requests and artifacts | `core/models.py` | `ProjectRequest`, `RequestFile`, `DocumentArtifact`, `GenerationRun`, `StatusEvent` |
| Job model exists | `core/models.py` | `ProcessingJob` has status/attempt/error/lock fields |
| Operational events exist | `core/models.py`, `core/operational_events.py` | Used for security/worker events |
| Telegram is intake layer | `bot/management/commands/runbot.py`, `bot/telegram_ui.py` | User-facing buttons and handlers |
| Work volume flow is separated | `bot/workflows/work_volume.py` | Orchestrates VOR Telegram flow |

## VOR module

| Claim | Evidence / component | Notes |
|---|---|---|
| Module registry exists | `core/modules.py` | `work_volume_translation`, `design_assignment` |
| Module routing exists | `core/module_routing.py` | Compatibility helper for request/module mapping |
| Precheck exists | `core/precheck.py` | File validation before processing |
| Pricing exists | `core/pricing.py` | Tiering/quote logic |
| Fake payment exists | `core/payments/fake.py` | Used for dev/test/free flow |
| Job enqueue exists | `core/jobs.py` | Idempotency key concept exists |
| Job processor exists | `core/work_volume_processor.py` | Runs processing and records artifact/status |
| Management command exists | `core/management/commands/process_vor_jobs.py` | CLI processing path |

## VOR document processing

| Claim | Evidence / component | Notes |
|---|---|---|
| Parser exists | `core/work_volume_parser.py` | Reads source tabular files |
| Normalized item model exists | `core/work_volume_normalizer.py` | Internal data structure |
| Renderer exists | `core/work_volume_renderer.py` | Writes import XLSX |
| Humanization rules exist | `core/work_name_humanization.py` | Cleanup/folding/naming rules |
| Quality gate exists | `core/quality_gates.py` | Blocks broken workbooks/names |
| PD linking exists | `core/pd_linking.py` | Source-backed PD reference model |

## Hermes/Makar integration

| Claim | Evidence / component | Notes |
|---|---|---|
| Worker adapter exists | `core/workers/hermes.py` | Calls Hermes CLI, expects JSON |
| Protected path guard exists | `core/workers/hermes.py` | Detects skill modifications |
| Prompt injection pre-scan exists | `core/prompt_injection_guard.py` | Blocks obvious hostile instructions before worker |
| Runtime contract exists | `docs/makar_runtime_contract.md` | Role boundaries for Makar |
| Integration plan exists | `HERMES_SKILL_INTEGRATION_PLAN.md` | Defines internal worker architecture |

## Known mismatch evidence

| Mismatch | Where to check | Why it matters |
|---|---|---|
| Job locking not fully enforced | `core/work_volume_processor.py` | Lock fields exist but transactional lock must be verified/implemented |
| Engine telemetry may be inaccurate | `core/work_volume_processor.py` | Some payloads historically wrote `deterministic` even when Hermes path selected |
| Hermes schema validation partial | `core/work_volume.py`, `core/workers/hermes.py` | JSON parse exists, but strict domain schema should be added |
| `needs_review` protocol incomplete | `core/work_volume.py` | Must be first-class in Makar output |
| Tool blast radius | `core/workers/hermes.py`, profile config | file/terminal/yolo requires sandbox or narrower runner |

## What this matrix is not

This is not proof that production is safe. It is a navigation map for reviewers.
