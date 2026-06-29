# Proektory Module Architecture Spec

Дата: 2026-06-19

Связанные документы:

- `docs/plans/VOR_END_TO_END_ROADMAP.md`
- `docs/plans/PROEKTORY_VOR_OPERATOR_SKILL_SPEC.md`
- `docs/plans/PROEKTORY_PAYMENT_FLOW.md`

## Verdict

Проекторий должен стать модульной Telegram-системой услуг, а не ботом с разрозненными кнопками.

ВОР — первый коммерческий модуль. ТЗ — следующий модуль, временно замороженный. Все будущие модули должны подключаться через общий product shell:

```text
module selection → intake → pre-check → offer/payment → processing job → artifact → delivery/admin
```

## Existing baseline

Current code already has useful base entities:

- `TelegramUser`
- `ProjectRequest`
- `RequestFile`
- `GenerationRun`
- `DocumentArtifact`
- `StatusEvent`

Current issue:

- ВОР currently uses `ProjectRequest.RequestType.ESTIMATE` + `package_type='work_volume_import'`;
- Telegram handler downloads file and runs full processing inline;
- no separate pre-check, offer, payment order or processing job boundary yet;
- module behavior is mostly hardcoded in bot handlers.

## Architecture goal

Create stable module contracts without overbuilding a plugin framework.

Do not introduce dynamic loading, database-driven DSL, or complex module marketplace. Use simple Python module definitions first.

## ModuleDefinition

Recommended file:

```text
core/modules.py
```

Core type:

```python
@dataclass(frozen=True)
class ModuleDefinition:
    module_type: str
    title: str
    description: str
    intake_type: str
    accepted_file_types: tuple[str, ...]
    requires_precheck: bool
    requires_payment: bool
    pricing_policy: str
    processor: str
    review_policy: str
    delivery_policy: str
    enabled: bool = True
```

Initial registry:

```python
WORK_VOLUME_TRANSLATION = ModuleDefinition(
    module_type='work_volume_translation',
    title='Подготовить ВОР для импорта',
    description='Подготовка XLSX ВОР для импорта без сметной экспертизы.',
    intake_type='single_file',
    accepted_file_types=('xlsx', 'csv', 'txt'),
    requires_precheck=True,
    requires_payment=True,
    pricing_policy='vor_sml_by_rows',
    processor='work_volume_translation',
    review_policy='risk_based',
    delivery_policy='telegram_document',
)

DESIGN_ASSIGNMENT = ModuleDefinition(
    module_type='design_assignment',
    title='Задание на проектирование',
    description='Анкета и DOCX задания на проектирование.',
    intake_type='questionnaire',
    accepted_file_types=('pdf', 'doc', 'docx', 'jpg', 'png'),
    requires_precheck=False,
    requires_payment=False,
    pricing_policy='',
    processor='design_assignment',
    review_policy='expert_review',
    delivery_policy='telegram_document',
    enabled=False,  # temporarily not priority in the ВОР roadmap
)
```

## Request type strategy

Current `ProjectRequest.RequestType` is service-oriented but not ideal for module routing.

Recommended incremental path:

### Phase A — no breaking migration

- Keep `request_type` for compatibility.
- For ВОР, continue using existing type if needed, but standardize:

```text
request_type = estimate
package_type = work_volume_translation
source_basis = telegram_vor_upload
```

- Add helper property/function:

```python
def module_type_for_request(request: ProjectRequest) -> str:
    if request.package_type == 'work_volume_translation' or request.package_type == 'work_volume_import':
        return 'work_volume_translation'
    if request.request_type == ProjectRequest.RequestType.DESIGN_ASSIGNMENT:
        return 'design_assignment'
    return request.request_type
```

### Phase B — explicit module field

Add:

```python
module_type = models.CharField(max_length=80, blank=True, db_index=True)
```

Backfill existing requests:

- design assignment → `design_assignment`;
- package_type `work_volume_import` → `work_volume_translation`.

Long term, module routing should use `module_type` directly.

## Status lifecycle

Existing statuses can be reused, but ВОР needs clearer semantics.

Recommended mapping:

| Lifecycle | Existing/needed status |
|---|---|
| draft | `draft` |
| awaiting file | `awaiting_files` |
| pre-check running | add `precheck_running` or use `normalizing` with event comment |
| file rejected | add `file_rejected` or use `failed` with recoverable reason |
| offer created | add `offer_created` or use `payment_pending` only after order exists |
| awaiting payment | `payment_pending` |
| paid | `paid` |
| queued | `generation_queued` |
| processing | `xlsx_rendering` / `normalizing` |
| quality gate | `qc_checking` |
| ready | `ready_to_deliver` |
| delivered | `delivered` |
| needs review | `needs_human_review` |
| failed | `failed` |

Recommended minimal implementation:

- add only statuses that materially reduce ambiguity: `PRECHECK_RUNNING`, `FILE_REJECTED`, `OFFER_CREATED`;
- reuse existing `PAYMENT_PENDING`, `PAID`, `GENERATION_QUEUED`, `XLSX_RENDERING`, `QC_CHECKING`, `READY_TO_DELIVER`, `DELIVERED`, `NEEDS_HUMAN_REVIEW`, `FAILED`.

## Services boundary

Recommended new modules:

```text
core/modules.py                    # registry
core/module_routing.py             # request/module helpers
core/precheck.py                   # pre-check contract + ВОР implementation
core/pricing.py                    # pricing policies
core/payments/base.py              # provider protocol/data types
core/payments/fake.py              # fake provider
core/jobs.py                       # enqueue/lock/process job services
core/quality_gates.py              # XLSX gate
core/work_volume_processor.py      # capability processor interface
bot/workflows/work_volume.py       # Telegram flow orchestration, thin layer
```

Keep files focused. Do not turn `runbot.py` into a bigger god file.

## CapabilityProcessor contract

```python
@dataclass(frozen=True)
class CapabilityResult:
    status: Literal['completed', 'needs_review', 'failed']
    artifact_path: Path | None
    items_count: int
    warnings: tuple[str, ...]
    output_payload: dict[str, Any]
    error_message: str = ''

class CapabilityProcessor(Protocol):
    capability: str

    def run(self, request: ProjectRequest, source_file: RequestFile) -> CapabilityResult:
        ...
```

For ВОР:

```python
class WorkVolumeProcessor:
    capability = 'work_volume_translation'
```

Internally it can call:

- deterministic parser/normalizer/renderer;
- Hermes skill adapter when configured;
- manual review fallback.

## Pre-check contract

```python
@dataclass(frozen=True)
class PrecheckResult:
    status: Literal['accepted', 'rejected', 'manual_estimate']
    detected_format: str
    estimated_rows: int
    confidence: Literal['high', 'medium', 'low']
    warnings: tuple[str, ...]
    reject_reason: str = ''
    pricing_inputs: dict[str, Any] = field(default_factory=dict)
```

Rules:

- no full paid output generation;
- must be fast;
- must never call paid/expensive operator by default;
- must be enough to decide whether to show price.

## Pricing contract

```python
@dataclass(frozen=True)
class PriceQuote:
    status: Literal['quoted', 'manual_estimate', 'not_billable']
    policy: str
    tier: str
    amount: Decimal | None
    currency: str
    description: str
    pricing_inputs: dict[str, Any]
```

For ВОР v1:

```text
policy = vor_sml_by_rows
```

Exact prices remain Ivan decision.

## ProcessingJob model

Recommended model:

```python
class ProcessingJob(TimestampedModel):
    class Status(models.TextChoices):
        QUEUED = 'queued', 'В очереди'
        RUNNING = 'running', 'В работе'
        SUCCEEDED = 'succeeded', 'Успешно'
        FAILED = 'failed', 'Ошибка'
        NEEDS_REVIEW = 'needs_review', 'Нужна проверка'
        CANCELLED = 'cancelled', 'Отменено'

    request = models.ForeignKey(ProjectRequest, on_delete=models.CASCADE, related_name='processing_jobs')
    module_type = models.CharField(max_length=80, db_index=True)
    capability = models.CharField(max_length=80)
    status = models.CharField(max_length=32, choices=Status.choices, default=Status.QUEUED)
    attempt = models.PositiveSmallIntegerField(default=0)
    idempotency_key = models.CharField(max_length=128, unique=True)
    locked_at = models.DateTimeField(null=True, blank=True)
    locked_by = models.CharField(max_length=128, blank=True)
    error_code = models.CharField(max_length=80, blank=True)
    error_message = models.TextField(blank=True)
    started_at = models.DateTimeField(null=True, blank=True)
    finished_at = models.DateTimeField(null=True, blank=True)
```

## Job service rules

- create one processing job per paid order/request attempt;
- duplicate paid event must not create duplicate job;
- worker locks job before running;
- worker records attempt;
- worker updates request status through `set_request_status`;
- failed job stores user-safe error;
- hard failures do not send broken file to user.

## Quality gate contract

```python
@dataclass(frozen=True)
class QualityGateResult:
    status: Literal['pass', 'warning', 'fail']
    checks: dict[str, bool]
    warnings: tuple[str, ...]
    errors: tuple[str, ...]
```

For ВОР XLSX, check:

- file exists;
- openpyxl opens;
- sheet `Вариант для импорта` exists;
- data rows start at 17;
- row count matches items count;
- no forbidden prefixes in column B;
- no negative quantities;
- warnings preserved.

## Telegram workflow responsibilities

Bot handlers should be thin:

- render module menu;
- accept user input/file;
- call services;
- send user-facing messages;
- never run full processing inline.

For ВОР, desired handler flow:

```text
receive file
  -> save RequestFile
  -> run pre-check service
  -> if rejected: tell user, allow new file
  -> if manual_estimate: status needs_human_review
  -> if accepted: create quote/order, show payment
```

After payment/job:

```text
worker finishes
  -> delivery service sends artifact
```

If direct bot-initiated delivery is easier in local dev, keep it behind a delivery service so it can move later.

## Admin requirements

Admin view/list should show for any module:

- module type;
- request status;
- files;
- payment status;
- processing jobs;
- generation runs;
- artifacts;
- warnings;
- quality gate;
- status events.

## Testing strategy

Unit tests:

- module registry returns ВОР and ТЗ definitions;
- module type helper maps old requests correctly;
- pre-check accepted/rejected/manual;
- pricing tiers;
- duplicate payment/job idempotency;
- quality gate pass/fail.

Integration tests:

- ВОР fake payment end-to-end service flow;
- duplicate webhook creates one job;
- worker produces artifact and status events;
- invalid output blocks delivery.

Bot tests:

- file accepted creates request + pre-check/offer;
- bad file rejected before payment;
- handler does not call full translation inline.

## Migration strategy

1. Add services and tests without changing user flow.
2. Add new models: payment/job/module_type if chosen.
3. Backfill module type for existing rows.
4. Move ВОР flow from inline processing to pre-check/payment/job.
5. Keep deterministic processing available during migration.
6. Only then integrate Hermes skill/hybrid path.

## Non-goals

- Generic SaaS plugin framework.
- Public web UI.
- Multi-file packages.
- Real payment before fake flow works.
- Dynamic module builder in admin.
- Rewriting ТЗ module during ВОР shell work.
