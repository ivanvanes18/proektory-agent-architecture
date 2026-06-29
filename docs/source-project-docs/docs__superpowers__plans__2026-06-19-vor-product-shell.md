# VOR Product Shell Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first executable product-shell slice for the Proektory VOR module: module registry, file pre-check, pricing quote, fake payment order, processing job shell, quality gate, and non-inline VOR processing.

**Architecture:** Keep Django/backend as the product owner: requests, files, payment orders, processing jobs, artifacts, status events, and admin visibility. Keep VOR deterministic processing as the first stable processor; Hermes/big-skill integration is deliberately left for the next plan after the shell exists. Telegram handlers become thin orchestration: save file, pre-check, quote, fake-pay, enqueue, then worker/management command processes and delivers artifacts through stored state.

**Tech Stack:** Python 3.13 via `uv`, Django 5.2, SQLite local dev/PostgreSQL later, aiogram 3, openpyxl, existing deterministic VOR parser/normalizer/renderer.

## Global Constraints

- Follow repo-local `AGENTS.md`: before changes, read `PRODUCT_PLAN_v1.md` and `IMPLEMENTATION_PROGRESS.md`.
- User-facing UI remains Telegram-only; Django/Admin/management commands are internal layers.
- Do not rewrite or expand the TЗ module in this phase.
- Do not introduce real payment provider credentials or real-money flow in this phase.
- Do not expose free-form Hermes/operator chat to users.
- VOR v1 is only import-ready XLSX preparation; no smeta expertise, volume verification, norm selection, or work pricing.
- Use fake payment first; real provider comes after legal/provider decision.
- Processing must move out of the Telegram handler into a `ProcessingJob` boundary.
- Do not claim completion until `uv run python manage.py check`, `uv run python manage.py makemigrations --check --dry-run`, and targeted tests pass.

---

## File Structure

Create:

- `core/modules.py` — static module registry and `ModuleDefinition` dataclass.
- `core/module_routing.py` — helper for mapping existing `ProjectRequest` rows to module type.
- `core/precheck.py` — `PrecheckResult` and VOR file pre-check service.
- `core/pricing.py` — `PriceQuote` and S/M/L VOR pricing policy with configured default dev prices.
- `core/payments/__init__.py` — payment package marker.
- `core/payments/base.py` — provider result dataclasses and protocol.
- `core/payments/fake.py` — fake provider and paid/fail/cancel service functions.
- `core/jobs.py` — processing job enqueue/lock/process service.
- `core/quality_gates.py` — VOR XLSX quality gate.
- `core/work_volume_processor.py` — deterministic capability processor around existing `translate_work_volume_file`.
- `core/management/commands/process_vor_jobs.py` — internal worker command.
- `bot/workflows/__init__.py` — workflow package marker.
- `bot/workflows/work_volume.py` — thin service functions for Telegram VOR flow.

Modify:

- `core/models.py` — add statuses, optional `module_type`, `source_checksum`; add `PaymentOrder`, `PaymentEvent`, `ProcessingJob`.
- `core/admin.py` — register/show payment/job fields.
- `bot/telegram_ui.py` — add pre-check/quote/payment/job messages.
- `bot/management/commands/runbot.py` — replace inline VOR processing with pre-check + fake-payment + enqueue commands.
- `core/tests.py` — add module/precheck/pricing/job/quality tests.
- `bot/tests.py` — add Telegram flow text/admin fake-pay tests.
- `IMPLEMENTATION_PROGRESS.md` — mark implementation plan created and track next phase.

---

### Task 1: Module registry and request module routing

**Files:**
- Create: `core/modules.py`
- Create: `core/module_routing.py`
- Test: `core/tests.py`

**Interfaces:**
- Produces: `ModuleDefinition`, `WORK_VOLUME_TRANSLATION`, `DESIGN_ASSIGNMENT`, `MODULES_BY_TYPE`, `enabled_modules()`, `get_module_definition(module_type: str)`, `module_type_for_request(request: ProjectRequest) -> str`.
- Consumes later: Telegram menu, pre-check/payment/job services.

- [ ] **Step 1: Write failing tests in `core/tests.py`**

Add imports:

```python
from core.module_routing import module_type_for_request
from core.modules import DESIGN_ASSIGNMENT, WORK_VOLUME_TRANSLATION, enabled_modules, get_module_definition
```

Add test class:

```python
class ModuleRegistryTests(TestCase):
    def test_work_volume_module_definition_is_enabled(self):
        module = get_module_definition('work_volume_translation')

        self.assertEqual(module.title, 'Подготовить ВОР для импорта')
        self.assertEqual(module.intake_type, 'single_file')
        self.assertEqual(module.accepted_file_types, ('xlsx', 'csv', 'txt'))
        self.assertTrue(module.requires_precheck)
        self.assertTrue(module.requires_payment)
        self.assertEqual(module.pricing_policy, 'vor_sml_by_rows')
        self.assertIn(WORK_VOLUME_TRANSLATION, enabled_modules())

    def test_design_assignment_module_exists_but_is_not_enabled_for_vor_phase(self):
        self.assertEqual(DESIGN_ASSIGNMENT.module_type, 'design_assignment')
        self.assertFalse(DESIGN_ASSIGNMENT.enabled)
        self.assertNotIn(DESIGN_ASSIGNMENT, enabled_modules())

    def test_module_type_for_request_maps_existing_work_volume_package(self):
        user = TelegramUser.objects.create(telegram_id=9001, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            package_type='work_volume_import',
        )

        self.assertEqual(module_type_for_request(request), 'work_volume_translation')

    def test_module_type_for_request_maps_design_assignment(self):
        user = TelegramUser.objects.create(telegram_id=9002, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.DESIGN_ASSIGNMENT,
        )

        self.assertEqual(module_type_for_request(request), 'design_assignment')
```

- [ ] **Step 2: Run tests to verify failure**

Run:

```bash
uv run python manage.py test core.tests.ModuleRegistryTests
```

Expected: import failure for missing `core.modules` / `core.module_routing`.

- [ ] **Step 3: Create `core/modules.py`**

```python
from __future__ import annotations

from dataclasses import dataclass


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
    accepted_file_types=('pdf', 'doc', 'docx', 'jpg', 'jpeg', 'png'),
    requires_precheck=False,
    requires_payment=False,
    pricing_policy='',
    processor='design_assignment',
    review_policy='expert_review',
    delivery_policy='telegram_document',
    enabled=False,
)

ALL_MODULES = (WORK_VOLUME_TRANSLATION, DESIGN_ASSIGNMENT)
MODULES_BY_TYPE = {module.module_type: module for module in ALL_MODULES}


def enabled_modules() -> tuple[ModuleDefinition, ...]:
    return tuple(module for module in ALL_MODULES if module.enabled)


def get_module_definition(module_type: str) -> ModuleDefinition:
    try:
        return MODULES_BY_TYPE[module_type]
    except KeyError as exc:
        raise ValueError(f'Неизвестный модуль Проектория: {module_type}') from exc
```

- [ ] **Step 4: Create `core/module_routing.py`**

```python
from __future__ import annotations

from core.models import ProjectRequest
from core.modules import DESIGN_ASSIGNMENT, WORK_VOLUME_TRANSLATION

WORK_VOLUME_PACKAGES = {'work_volume_import', 'work_volume_translation'}


def module_type_for_request(request: ProjectRequest) -> str:
    if getattr(request, 'module_type', ''):
        return request.module_type
    if request.package_type in WORK_VOLUME_PACKAGES:
        return WORK_VOLUME_TRANSLATION.module_type
    if request.request_type == ProjectRequest.RequestType.DESIGN_ASSIGNMENT:
        return DESIGN_ASSIGNMENT.module_type
    return request.request_type
```

- [ ] **Step 5: Run tests and commit**

Run:

```bash
uv run python manage.py test core.tests.ModuleRegistryTests
uv run python manage.py check
```

Expected: both pass.

Commit:

```bash
git add core/modules.py core/module_routing.py core/tests.py
git commit -m "feat: add Proektory module registry"
```

---

### Task 2: Models for module type, payments, and processing jobs

**Files:**
- Modify: `core/models.py`
- Modify: `core/admin.py`
- Create: generated migration under `core/migrations/`
- Test: `core/tests.py`

**Interfaces:**
- Produces: `ProjectRequest.module_type`, `RequestFile.source_checksum`, `PaymentOrder`, `PaymentEvent`, `ProcessingJob`.
- Consumes later: payment service, job service, admin, bot flow.

- [ ] **Step 1: Write failing model tests in `core/tests.py`**

Add:

```python
class ProductShellModelTests(TestCase):
    def test_payment_order_and_processing_job_store_idempotency_keys(self):
        user = TelegramUser.objects.create(telegram_id=9101, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
        )

        order = PaymentOrder.objects.create(
            request=request,
            provider='fake',
            status=PaymentOrder.Status.AWAITING_PAYMENT,
            amount='990.00',
            currency='RUB',
            description='Подготовка ВОР для импорта',
            idempotency_key='payment:9101',
            pricing_policy='vor_sml_by_rows',
            pricing_payload={'tier': 'small'},
        )
        job = ProcessingJob.objects.create(
            request=request,
            module_type='work_volume_translation',
            capability='work_volume_translation',
            idempotency_key='process:9101',
        )

        self.assertEqual(order.request, request)
        self.assertEqual(order.status, PaymentOrder.Status.AWAITING_PAYMENT)
        self.assertEqual(job.status, ProcessingJob.Status.QUEUED)
        self.assertEqual(str(order), f'Payment #{order.id} — fake — awaiting_payment')
        self.assertEqual(str(job), f'Job #{job.id} — work_volume_translation — queued')

    def test_request_file_can_store_source_checksum(self):
        user = TelegramUser.objects.create(telegram_id=9102, full_name='Клиент')
        request = ProjectRequest.objects.create(user=user, request_type=ProjectRequest.RequestType.ESTIMATE)
        request_file = RequestFile.objects.create(
            request=request,
            file_name='source.xlsx',
            storage_path='/tmp/source.xlsx',
            file_category='work_volume_source',
            source_checksum='abc123',
        )

        self.assertEqual(request_file.source_checksum, 'abc123')
```

Also update imports:

```python
from core.models import (..., PaymentOrder, PaymentEvent, ProcessingJob, RequestFile, ...)
```

- [ ] **Step 2: Run tests to verify failure**

Run:

```bash
uv run python manage.py test core.tests.ProductShellModelTests
```

Expected: import/attribute errors for missing models/fields.

- [ ] **Step 3: Modify `core/models.py`**

Add statuses to `ProjectRequest.Status`:

```python
PRECHECK_RUNNING = 'precheck_running', 'Проверка файла'
FILE_REJECTED = 'file_rejected', 'Файл отклонён'
OFFER_CREATED = 'offer_created', 'Предложение создано'
PAYMENT_FAILED = 'payment_failed', 'Ошибка оплаты'
REFUNDED = 'refunded', 'Возврат'
```

Add fields to `ProjectRequest` near `request_type`:

```python
module_type = models.CharField(max_length=80, blank=True, db_index=True)
```

Add field to `RequestFile`:

```python
source_checksum = models.CharField(max_length=128, blank=True, db_index=True)
```

Add models after `DocumentArtifact` and before `StatusEvent`:

```python
class PaymentOrder(TimestampedModel):
    class Status(models.TextChoices):
        CREATED = 'created', 'Создан'
        AWAITING_PAYMENT = 'awaiting_payment', 'Ожидает оплаты'
        PAID = 'paid', 'Оплачен'
        FAILED = 'failed', 'Ошибка оплаты'
        CANCELLED = 'cancelled', 'Отменён'
        REFUNDED = 'refunded', 'Возвращён'

    request = models.ForeignKey(ProjectRequest, on_delete=models.PROTECT, related_name='payment_orders')
    provider = models.CharField(max_length=64)
    status = models.CharField(max_length=32, choices=Status.choices, default=Status.CREATED)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    currency = models.CharField(max_length=3, default='RUB')
    description = models.CharField(max_length=255)
    external_payment_id = models.CharField(max_length=255, blank=True, db_index=True)
    payment_url = models.URLField(blank=True)
    idempotency_key = models.CharField(max_length=128, unique=True)
    pricing_policy = models.CharField(max_length=80, blank=True)
    pricing_payload = models.JSONField(default=dict, blank=True)
    provider_payload = models.JSONField(default=dict, blank=True)
    paid_at = models.DateTimeField(null=True, blank=True)
    cancelled_at = models.DateTimeField(null=True, blank=True)
    refunded_at = models.DateTimeField(null=True, blank=True)

    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Платёж'
        verbose_name_plural = 'Платежи'

    def __str__(self) -> str:
        return f'Payment #{self.pk} — {self.provider} — {self.status}'


class PaymentEvent(TimestampedModel):
    order = models.ForeignKey(PaymentOrder, on_delete=models.CASCADE, related_name='events')
    provider = models.CharField(max_length=64)
    event_type = models.CharField(max_length=80)
    external_event_id = models.CharField(max_length=255, blank=True)
    payload = models.JSONField(default=dict, blank=True)
    processed_at = models.DateTimeField(null=True, blank=True)
    processing_error = models.TextField(blank=True)

    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Событие платежа'
        verbose_name_plural = 'События платежей'

    def __str__(self) -> str:
        return f'{self.provider}: {self.event_type}'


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

    class Meta:
        ordering = ['-created_at']
        verbose_name = 'Задача обработки'
        verbose_name_plural = 'Задачи обработки'

    def __str__(self) -> str:
        return f'Job #{self.pk} — {self.module_type} — {self.status}'
```

- [ ] **Step 4: Register admin models in `core/admin.py`**

Add imports and registrations following existing style:

```python
@admin.register(PaymentOrder)
class PaymentOrderAdmin(admin.ModelAdmin):
    list_display = ('id', 'request', 'provider', 'status', 'amount', 'currency', 'created_at', 'paid_at')
    list_filter = ('provider', 'status', 'currency')
    search_fields = ('idempotency_key', 'external_payment_id', 'request__id')


@admin.register(PaymentEvent)
class PaymentEventAdmin(admin.ModelAdmin):
    list_display = ('id', 'order', 'provider', 'event_type', 'processed_at', 'created_at')
    list_filter = ('provider', 'event_type')
    search_fields = ('external_event_id', 'order__id')


@admin.register(ProcessingJob)
class ProcessingJobAdmin(admin.ModelAdmin):
    list_display = ('id', 'request', 'module_type', 'capability', 'status', 'attempt', 'created_at', 'finished_at')
    list_filter = ('module_type', 'capability', 'status')
    search_fields = ('idempotency_key', 'request__id')
```

- [ ] **Step 5: Create migration and run model tests**

Run:

```bash
uv run python manage.py makemigrations core
uv run python manage.py test core.tests.ProductShellModelTests
uv run python manage.py makemigrations --check --dry-run
```

Expected: migration created, tests pass, dry-run reports no changes.

- [ ] **Step 6: Commit**

```bash
git add core/models.py core/admin.py core/migrations core/tests.py
git commit -m "feat: add VOR product shell models"
```

---

### Task 3: VOR pre-check and pricing quote services

**Files:**
- Create: `core/precheck.py`
- Create: `core/pricing.py`
- Modify: `core/tests.py`

**Interfaces:**
- Produces: `PrecheckResult`, `precheck_work_volume_file(path: Path)`, `PriceQuote`, `quote_vor_price(precheck: PrecheckResult)`.
- Consumes later: bot workflow and payment order creation.

- [ ] **Step 1: Write failing tests**

Add to `core/tests.py`:

```python
from core.precheck import PrecheckStatus, precheck_work_volume_file
from core.pricing import quote_vor_price
```

Add tests:

```python
class WorkVolumePrecheckAndPricingTests(TestCase):
    def test_precheck_accepts_existing_security_fixture(self):
        fixture = Path('core/test_fixtures/work_volume/security_system_sample.xlsx')

        result = precheck_work_volume_file(fixture)

        self.assertEqual(result.status, PrecheckStatus.ACCEPTED)
        self.assertEqual(result.detected_format, 'xlsx')
        self.assertGreater(result.estimated_rows, 0)
        self.assertIn(result.confidence, {'high', 'medium'})
        self.assertEqual(result.pricing_inputs['row_count'], result.estimated_rows)

    def test_precheck_rejects_unsupported_file(self):
        with TemporaryDirectory() as tmpdir:
            path = Path(tmpdir) / 'bad.pdf'
            path.write_bytes(b'%PDF fake')

            result = precheck_work_volume_file(path)

        self.assertEqual(result.status, PrecheckStatus.REJECTED)
        self.assertEqual(result.detected_format, 'unknown')
        self.assertIn('XLSX, CSV или TXT', result.reject_reason)

    def test_quote_vor_price_uses_row_tiers(self):
        fixture = Path('core/test_fixtures/work_volume/security_system_sample.xlsx')
        precheck = precheck_work_volume_file(fixture)

        quote = quote_vor_price(precheck)

        self.assertEqual(quote.status, 'quoted')
        self.assertEqual(quote.policy, 'vor_sml_by_rows')
        self.assertEqual(quote.currency, 'RUB')
        self.assertIsNotNone(quote.amount)
        self.assertIn(quote.tier, {'small', 'medium', 'large'})

    def test_quote_vor_price_requires_manual_estimate_for_rejected_precheck(self):
        with TemporaryDirectory() as tmpdir:
            path = Path(tmpdir) / 'bad.pdf'
            path.write_bytes(b'%PDF fake')
            precheck = precheck_work_volume_file(path)

        quote = quote_vor_price(precheck)

        self.assertEqual(quote.status, 'not_billable')
        self.assertIsNone(quote.amount)
```

- [ ] **Step 2: Run tests to verify failure**

```bash
uv run python manage.py test core.tests.WorkVolumePrecheckAndPricingTests
```

Expected: missing modules/imports.

- [ ] **Step 3: Create `core/precheck.py`**

```python
from __future__ import annotations

from dataclasses import dataclass, field
from enum import StrEnum
from pathlib import Path
from typing import Literal

from core.work_volume_parser import WorkVolumeParseError, parse_work_volume_file


class PrecheckStatus(StrEnum):
    ACCEPTED = 'accepted'
    REJECTED = 'rejected'
    MANUAL_ESTIMATE = 'manual_estimate'


@dataclass(frozen=True)
class PrecheckResult:
    status: PrecheckStatus
    detected_format: str
    estimated_rows: int
    confidence: Literal['high', 'medium', 'low']
    warnings: tuple[str, ...] = ()
    reject_reason: str = ''
    pricing_inputs: dict[str, object] = field(default_factory=dict)


SUPPORTED_SUFFIXES = {'.xlsx': 'xlsx', '.csv': 'csv', '.txt': 'txt'}
MANUAL_ESTIMATE_ROWS = 500


def precheck_work_volume_file(path: Path) -> PrecheckResult:
    path = path.expanduser().resolve()
    detected_format = SUPPORTED_SUFFIXES.get(path.suffix.lower(), 'unknown')
    if detected_format == 'unknown':
        return PrecheckResult(
            status=PrecheckStatus.REJECTED,
            detected_format='unknown',
            estimated_rows=0,
            confidence='low',
            reject_reason='Для подготовки ВОР нужен файл XLSX, CSV или TXT.',
        )
    if not path.exists():
        return PrecheckResult(
            status=PrecheckStatus.REJECTED,
            detected_format=detected_format,
            estimated_rows=0,
            confidence='low',
            reject_reason='Файл не найден после загрузки.',
        )
    try:
        parsed = parse_work_volume_file(path)
    except (WorkVolumeParseError, ValueError) as exc:
        return PrecheckResult(
            status=PrecheckStatus.REJECTED,
            detected_format=detected_format,
            estimated_rows=0,
            confidence='low',
            reject_reason=str(exc),
        )
    rows = len(parsed.items)
    if rows <= 0:
        return PrecheckResult(
            status=PrecheckStatus.REJECTED,
            detected_format=detected_format,
            estimated_rows=0,
            confidence='low',
            reject_reason='В файле не найдены строки ведомости объёмов работ.',
        )
    confidence: Literal['high', 'medium', 'low'] = 'high' if rows <= 200 else 'medium'
    status = PrecheckStatus.MANUAL_ESTIMATE if rows > MANUAL_ESTIMATE_ROWS else PrecheckStatus.ACCEPTED
    warnings = () if status == PrecheckStatus.ACCEPTED else (f'Файл содержит {rows} строк; нужна ручная оценка.',)
    return PrecheckResult(
        status=status,
        detected_format=detected_format,
        estimated_rows=rows,
        confidence=confidence,
        warnings=warnings,
        pricing_inputs={'row_count': rows, 'complexity': confidence},
    )
```

- [ ] **Step 4: Create `core/pricing.py`**

```python
from __future__ import annotations

from dataclasses import dataclass, field
from decimal import Decimal
from typing import Literal

from core.precheck import PrecheckResult, PrecheckStatus


@dataclass(frozen=True)
class PriceQuote:
    status: Literal['quoted', 'manual_estimate', 'not_billable']
    policy: str
    tier: str
    amount: Decimal | None
    currency: str
    description: str
    pricing_inputs: dict[str, object] = field(default_factory=dict)


VOR_PRICE_TIERS = (
    ('small', 50, Decimal('990.00')),
    ('medium', 200, Decimal('1990.00')),
    ('large', 500, Decimal('3990.00')),
)


def quote_vor_price(precheck: PrecheckResult) -> PriceQuote:
    if precheck.status == PrecheckStatus.REJECTED:
        return PriceQuote(
            status='not_billable',
            policy='vor_sml_by_rows',
            tier='rejected',
            amount=None,
            currency='RUB',
            description='Файл не подходит для автоматической подготовки ВОР.',
            pricing_inputs=precheck.pricing_inputs,
        )
    if precheck.status == PrecheckStatus.MANUAL_ESTIMATE:
        return PriceQuote(
            status='manual_estimate',
            policy='vor_sml_by_rows',
            tier='manual',
            amount=None,
            currency='RUB',
            description='Нужна ручная оценка стоимости подготовки ВОР.',
            pricing_inputs=precheck.pricing_inputs,
        )
    for tier, max_rows, amount in VOR_PRICE_TIERS:
        if precheck.estimated_rows <= max_rows:
            return PriceQuote(
                status='quoted',
                policy='vor_sml_by_rows',
                tier=tier,
                amount=amount,
                currency='RUB',
                description=f'Подготовка ВОР для импорта, тариф {tier}.',
                pricing_inputs=precheck.pricing_inputs,
            )
    return PriceQuote(
        status='manual_estimate',
        policy='vor_sml_by_rows',
        tier='manual',
        amount=None,
        currency='RUB',
        description='Нужна ручная оценка стоимости подготовки ВОР.',
        pricing_inputs=precheck.pricing_inputs,
    )
```

- [ ] **Step 5: Run tests and commit**

```bash
uv run python manage.py test core.tests.WorkVolumePrecheckAndPricingTests
uv run python manage.py check
```

Expected: pass.

Commit:

```bash
git add core/precheck.py core/pricing.py core/tests.py
git commit -m "feat: add VOR precheck and pricing"
```

---

### Task 4: Fake payment provider and idempotent paid handling

**Files:**
- Create: `core/payments/__init__.py`
- Create: `core/payments/base.py`
- Create: `core/payments/fake.py`
- Modify: `core/tests.py`

**Interfaces:**
- Produces: `create_fake_payment_order(request, quote, source_checksum)`, `mark_fake_order_paid(order_id, actor_id='')`, `mark_fake_order_failed(order_id, actor_id='')`.
- Consumes later: bot `/admin_fake_pay`, job enqueue service.

- [ ] **Step 1: Write failing tests**

Add imports:

```python
from core.payments.fake import create_fake_payment_order, mark_fake_order_failed, mark_fake_order_paid
from core.pricing import quote_vor_price
from core.precheck import precheck_work_volume_file
from core.models import PaymentOrder, ProcessingJob
```

Add tests:

```python
class FakePaymentProviderTests(TestCase):
    def test_create_fake_payment_order_is_idempotent_for_same_request_and_file(self):
        user = TelegramUser.objects.create(telegram_id=9201, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
        )
        precheck = precheck_work_volume_file(Path('core/test_fixtures/work_volume/security_system_sample.xlsx'))
        quote = quote_vor_price(precheck)

        first = create_fake_payment_order(request, quote, source_checksum='checksum-1')
        second = create_fake_payment_order(request, quote, source_checksum='checksum-1')

        self.assertEqual(first.id, second.id)
        self.assertEqual(PaymentOrder.objects.count(), 1)
        self.assertEqual(first.status, PaymentOrder.Status.AWAITING_PAYMENT)
        self.assertIn('/admin_fake_pay', first.payment_url)

    def test_mark_fake_order_paid_is_idempotent_and_sets_request_paid(self):
        user = TelegramUser.objects.create(telegram_id=9202, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
        )
        precheck = precheck_work_volume_file(Path('core/test_fixtures/work_volume/security_system_sample.xlsx'))
        quote = quote_vor_price(precheck)
        order = create_fake_payment_order(request, quote, source_checksum='checksum-2')

        paid_first = mark_fake_order_paid(order.id, actor_id='admin')
        paid_second = mark_fake_order_paid(order.id, actor_id='admin')

        request.refresh_from_db()
        self.assertEqual(paid_first.id, paid_second.id)
        self.assertEqual(PaymentOrder.objects.get(id=order.id).status, PaymentOrder.Status.PAID)
        self.assertEqual(request.status, ProjectRequest.Status.PAID)
        self.assertIsNotNone(request.paid_at)

    def test_mark_fake_order_failed_does_not_mark_request_paid(self):
        user = TelegramUser.objects.create(telegram_id=9203, full_name='Клиент')
        request = ProjectRequest.objects.create(user=user, request_type=ProjectRequest.RequestType.ESTIMATE)
        precheck = precheck_work_volume_file(Path('core/test_fixtures/work_volume/security_system_sample.xlsx'))
        quote = quote_vor_price(precheck)
        order = create_fake_payment_order(request, quote, source_checksum='checksum-3')

        mark_fake_order_failed(order.id, actor_id='admin')

        request.refresh_from_db()
        order.refresh_from_db()
        self.assertEqual(order.status, PaymentOrder.Status.FAILED)
        self.assertEqual(request.status, ProjectRequest.Status.PAYMENT_FAILED)
        self.assertIsNone(request.paid_at)
```

- [ ] **Step 2: Run tests to verify failure**

```bash
uv run python manage.py test core.tests.FakePaymentProviderTests
```

Expected: missing payment package/functions.

- [ ] **Step 3: Create `core/payments/base.py`**

```python
from __future__ import annotations

from collections.abc import Mapping
from dataclasses import dataclass
from typing import Any, Literal, Protocol

from core.models import PaymentOrder


@dataclass(frozen=True)
class PaymentCreateResult:
    external_payment_id: str
    payment_url: str
    provider_payload: dict[str, Any]


@dataclass(frozen=True)
class PaymentEventResult:
    external_payment_id: str
    status: Literal['paid', 'failed', 'cancelled', 'refunded', 'unknown']
    event_type: str
    payload: dict[str, Any]


class PaymentProvider(Protocol):
    provider_name: str

    def create_payment(self, order: PaymentOrder) -> PaymentCreateResult:
        ...

    def parse_webhook(self, payload: bytes, headers: Mapping[str, str]) -> PaymentEventResult:
        ...

    def get_status(self, order: PaymentOrder) -> str:
        ...

    def refund(self, order: PaymentOrder, reason: str) -> dict[str, Any]:
        ...
```

- [ ] **Step 4: Create `core/payments/fake.py`**

```python
from __future__ import annotations

from django.db import transaction
from django.utils import timezone

from core.models import PaymentEvent, PaymentOrder, ProjectRequest
from core.pricing import PriceQuote
from core.services import set_request_status

FAKE_PROVIDER = 'fake'


def _payment_idempotency_key(request: ProjectRequest, source_checksum: str, quote: PriceQuote) -> str:
    return f'payment:{request.id}:{source_checksum}:{quote.policy}:{quote.tier}'


def create_fake_payment_order(request: ProjectRequest, quote: PriceQuote, *, source_checksum: str) -> PaymentOrder:
    if quote.status != 'quoted' or quote.amount is None:
        raise ValueError('Нельзя создать платёж без рассчитанной цены.')
    key = _payment_idempotency_key(request, source_checksum, quote)
    order, created = PaymentOrder.objects.get_or_create(
        idempotency_key=key,
        defaults={
            'request': request,
            'provider': FAKE_PROVIDER,
            'status': PaymentOrder.Status.AWAITING_PAYMENT,
            'amount': quote.amount,
            'currency': quote.currency,
            'description': quote.description,
            'external_payment_id': f'fake-{key}',
            'payment_url': f'/admin_fake_pay {request.id}',
            'pricing_policy': quote.policy,
            'pricing_payload': {
                'tier': quote.tier,
                'pricing_inputs': quote.pricing_inputs,
            },
            'provider_payload': {'provider': FAKE_PROVIDER, 'mode': 'manual_admin_command'},
        },
    )
    if created:
        set_request_status(
            request,
            ProjectRequest.Status.PAYMENT_PENDING,
            actor_type='system',
            comment=f'Создан тестовый платёж по тарифу {quote.tier}.',
        )
    return order


@transaction.atomic
def mark_fake_order_paid(order_id: int, *, actor_id: str = '') -> PaymentOrder:
    order = PaymentOrder.objects.select_for_update().select_related('request').get(id=order_id, provider=FAKE_PROVIDER)
    if order.status == PaymentOrder.Status.PAID:
        return order
    now = timezone.now()
    order.status = PaymentOrder.Status.PAID
    order.paid_at = now
    order.save(update_fields=['status', 'paid_at', 'updated_at'])
    PaymentEvent.objects.create(
        order=order,
        provider=FAKE_PROVIDER,
        event_type='paid',
        external_event_id=f'fake-paid-{order.id}',
        payload={'status': 'paid'},
        processed_at=now,
    )
    request = order.request
    request.paid_at = now
    request.save(update_fields=['paid_at', 'updated_at'])
    set_request_status(
        request,
        ProjectRequest.Status.PAID,
        actor_type='admin',
        actor_id=actor_id,
        comment=f'Тестовый платёж #{order.id} отмечен как оплаченный.',
    )
    return order


@transaction.atomic
def mark_fake_order_failed(order_id: int, *, actor_id: str = '') -> PaymentOrder:
    order = PaymentOrder.objects.select_for_update().select_related('request').get(id=order_id, provider=FAKE_PROVIDER)
    if order.status == PaymentOrder.Status.FAILED:
        return order
    order.status = PaymentOrder.Status.FAILED
    order.save(update_fields=['status', 'updated_at'])
    PaymentEvent.objects.create(
        order=order,
        provider=FAKE_PROVIDER,
        event_type='failed',
        external_event_id=f'fake-failed-{order.id}',
        payload={'status': 'failed'},
        processed_at=timezone.now(),
    )
    set_request_status(
        order.request,
        ProjectRequest.Status.PAYMENT_FAILED,
        actor_type='admin',
        actor_id=actor_id,
        comment=f'Тестовый платёж #{order.id} отмечен как ошибочный.',
    )
    return order
```

Create empty `core/payments/__init__.py`.

- [ ] **Step 5: Run tests and commit**

```bash
uv run python manage.py test core.tests.FakePaymentProviderTests
uv run python manage.py test core.tests.ProductShellModelTests
```

Expected: pass.

Commit:

```bash
git add core/payments core/tests.py
git commit -m "feat: add fake payment flow"
```

---

### Task 5: Quality gate and deterministic VOR processor

**Files:**
- Create: `core/quality_gates.py`
- Create: `core/work_volume_processor.py`
- Modify: `core/tests.py`

**Interfaces:**
- Produces: `validate_vor_import_workbook(path, expected_items_count=None)`, `WorkVolumeProcessor.run(request, source_file)`.
- Consumes later: job worker.

- [ ] **Step 1: Write failing tests**

Add imports:

```python
from core.quality_gates import validate_vor_import_workbook
from core.work_volume_processor import WorkVolumeProcessor
```

Add tests:

```python
class WorkVolumeQualityGateTests(TestCase):
    def test_quality_gate_passes_rendered_vor_workbook(self):
        fixture = Path('core/test_fixtures/work_volume/security_system_sample.xlsx')
        result = translate_work_volume_file(fixture)

        gate = validate_vor_import_workbook(result.workbook_path, expected_items_count=result.items_count)

        self.assertIn(gate.status, {'pass', 'warning'})
        self.assertTrue(gate.checks['openpyxl_readable'])
        self.assertTrue(gate.checks['sheet_exists'])
        self.assertTrue(gate.checks['forbidden_prefixes_absent'])

    def test_quality_gate_fails_for_forbidden_prefix(self):
        with TemporaryDirectory() as tmpdir:
            path = Path(tmpdir) / 'bad.xlsx'
            workbook = Workbook()
            sheet = workbook.active
            sheet.title = 'Вариант для импорта'
            sheet['A17'] = 1
            sheet['B17'] = 'Поставка камеры'
            sheet['C17'] = 'шт'
            sheet['D17'] = 1
            workbook.save(path)

            gate = validate_vor_import_workbook(path, expected_items_count=1)

        self.assertEqual(gate.status, 'fail')
        self.assertFalse(gate.checks['forbidden_prefixes_absent'])
        self.assertTrue(any('Поставка' in error for error in gate.errors))

class WorkVolumeProcessorTests(TestCase):
    def test_processor_creates_artifact_payload_for_request_file(self):
        user = TelegramUser.objects.create(telegram_id=9301, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
        )
        source = RequestFile.objects.create(
            request=request,
            file_name='security_system_sample.xlsx',
            storage_path='core/test_fixtures/work_volume/security_system_sample.xlsx',
            file_category='work_volume_source',
        )

        result = WorkVolumeProcessor().run(request, source)

        self.assertEqual(result.status, 'completed')
        self.assertIsNotNone(result.artifact_path)
        self.assertGreater(result.items_count, 0)
        self.assertEqual(result.output_payload['engine'], 'deterministic')
```

- [ ] **Step 2: Run tests to verify failure**

```bash
uv run python manage.py test core.tests.WorkVolumeQualityGateTests core.tests.WorkVolumeProcessorTests
```

Expected: missing modules.

- [ ] **Step 3: Create `core/quality_gates.py`**

```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
from typing import Literal

from openpyxl import load_workbook

FORBIDDEN_PREFIXES = ('Поставка', 'Оборудование:', 'Материал:', 'Ресурс:')


@dataclass(frozen=True)
class QualityGateResult:
    status: Literal['pass', 'warning', 'fail']
    checks: dict[str, bool]
    warnings: tuple[str, ...]
    errors: tuple[str, ...]


def validate_vor_import_workbook(path: Path, *, expected_items_count: int | None = None) -> QualityGateResult:
    path = Path(path)
    checks = {
        'file_exists': path.exists(),
        'openpyxl_readable': False,
        'sheet_exists': False,
        'has_rows_from_17': False,
        'items_count_matches': expected_items_count is None,
        'forbidden_prefixes_absent': True,
        'no_negative_quantities': True,
    }
    warnings: list[str] = []
    errors: list[str] = []
    if not checks['file_exists']:
        return QualityGateResult('fail', checks, (), (f'Файл результата не найден: {path}',))
    try:
        workbook = load_workbook(path, read_only=True, data_only=True)
    except Exception as exc:  # noqa: BLE001
        errors.append(f'XLSX не открывается: {exc}')
        return QualityGateResult('fail', checks, (), tuple(errors))
    checks['openpyxl_readable'] = True
    try:
        if 'Вариант для импорта' not in workbook.sheetnames:
            errors.append('Нет листа “Вариант для импорта”.')
            return QualityGateResult('fail', checks, (), tuple(errors))
        checks['sheet_exists'] = True
        sheet = workbook['Вариант для импорта']
        rendered_rows = 0
        for row_index, row in enumerate(sheet.iter_rows(min_row=17, max_col=4, values_only=True), start=17):
            number, name, unit, quantity = row
            if number in (None, '') and name in (None, '') and unit in (None, '') and quantity in (None, ''):
                continue
            if not str(name or '').strip():
                warnings.append(f'Строка {row_index}: пустое наименование.')
                continue
            rendered_rows += 1
            name_text = str(name).strip()
            for prefix in FORBIDDEN_PREFIXES:
                if name_text.startswith(prefix):
                    checks['forbidden_prefixes_absent'] = False
                    errors.append(f'Строка {row_index}: запрещённый префикс “{prefix}”.')
            try:
                if quantity not in (None, '') and float(str(quantity).replace(',', '.')) < 0:
                    checks['no_negative_quantities'] = False
                    errors.append(f'Строка {row_index}: отрицательный объём.')
            except ValueError:
                warnings.append(f'Строка {row_index}: объём не похож на число.')
        checks['has_rows_from_17'] = rendered_rows > 0
        if not checks['has_rows_from_17']:
            errors.append('Нет строк результата начиная с 17-й строки.')
        if expected_items_count is not None:
            checks['items_count_matches'] = rendered_rows == expected_items_count
            if not checks['items_count_matches']:
                errors.append(f'Количество строк результата {rendered_rows} не совпадает с expected_items_count={expected_items_count}.')
    finally:
        workbook.close()
    status: Literal['pass', 'warning', 'fail'] = 'fail' if errors else ('warning' if warnings else 'pass')
    return QualityGateResult(status, checks, tuple(warnings), tuple(errors))
```

- [ ] **Step 4: Create `core/work_volume_processor.py`**

```python
from __future__ import annotations

from dataclasses import dataclass
from pathlib import Path
from typing import Any, Literal

from core.models import ProjectRequest, RequestFile
from core.quality_gates import validate_vor_import_workbook
from core.work_volume import WorkVolumeTranslationError, translate_work_volume_file


@dataclass(frozen=True)
class CapabilityResult:
    status: Literal['completed', 'needs_review', 'failed']
    artifact_path: Path | None
    items_count: int
    warnings: tuple[str, ...]
    output_payload: dict[str, Any]
    error_message: str = ''


class WorkVolumeProcessor:
    capability = 'work_volume_translation'

    def run(self, request: ProjectRequest, source_file: RequestFile) -> CapabilityResult:
        try:
            result = translate_work_volume_file(Path(source_file.storage_path))
        except WorkVolumeTranslationError as exc:
            return CapabilityResult(
                status='failed',
                artifact_path=None,
                items_count=0,
                warnings=(),
                output_payload={'engine': 'deterministic'},
                error_message=str(exc),
            )
        gate = validate_vor_import_workbook(result.workbook_path, expected_items_count=result.items_count)
        payload = {
            'engine': 'deterministic',
            'output_path': str(result.workbook_path),
            'items_count': result.items_count,
            'source_summary': result.source_summary,
            'warnings': list(result.warnings),
            'quality_gate': {
                'status': gate.status,
                'checks': gate.checks,
                'warnings': list(gate.warnings),
                'errors': list(gate.errors),
            },
        }
        if gate.status == 'fail':
            return CapabilityResult(
                status='needs_review',
                artifact_path=result.workbook_path,
                items_count=result.items_count,
                warnings=tuple(result.warnings) + gate.warnings,
                output_payload=payload,
                error_message='XLSX создан, но не прошёл quality gate.',
            )
        return CapabilityResult(
            status='completed',
            artifact_path=result.workbook_path,
            items_count=result.items_count,
            warnings=tuple(result.warnings) + gate.warnings,
            output_payload=payload,
        )
```

- [ ] **Step 5: Run tests and commit**

```bash
uv run python manage.py test core.tests.WorkVolumeQualityGateTests core.tests.WorkVolumeProcessorTests
```

Expected: pass.

Commit:

```bash
git add core/quality_gates.py core/work_volume_processor.py core/tests.py
git commit -m "feat: add VOR quality gate and processor"
```

---

### Task 6: Processing job service and worker command

**Files:**
- Create: `core/jobs.py`
- Create: `core/management/commands/process_vor_jobs.py`
- Modify: `core/tests.py`

**Interfaces:**
- Produces: `enqueue_processing_job(request, payment_order, source_file)`, `process_next_job(worker_id='local')`, `process_job(job, worker_id='local')`.
- Consumes later: fake payment paid handler and bot/admin commands.

- [ ] **Step 1: Write failing tests**

Add imports:

```python
from core.jobs import enqueue_processing_job, process_next_job
```

Add tests:

```python
class ProcessingJobServiceTests(TestCase):
    def test_enqueue_processing_job_is_idempotent(self):
        user = TelegramUser.objects.create(telegram_id=9401, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
            status=ProjectRequest.Status.PAID,
        )
        source = RequestFile.objects.create(
            request=request,
            file_name='security_system_sample.xlsx',
            storage_path='core/test_fixtures/work_volume/security_system_sample.xlsx',
            file_category='work_volume_source',
            source_checksum='job-checksum',
        )
        order = PaymentOrder.objects.create(
            request=request,
            provider='fake',
            status=PaymentOrder.Status.PAID,
            amount='990.00',
            currency='RUB',
            description='Подготовка ВОР',
            idempotency_key='payment-job-1',
        )

        first = enqueue_processing_job(request, order, source)
        second = enqueue_processing_job(request, order, source)

        self.assertEqual(first.id, second.id)
        self.assertEqual(ProcessingJob.objects.count(), 1)
        request.refresh_from_db()
        self.assertEqual(request.status, ProjectRequest.Status.GENERATION_QUEUED)

    def test_process_next_job_creates_artifact_and_generation_run(self):
        user = TelegramUser.objects.create(telegram_id=9402, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
            status=ProjectRequest.Status.PAID,
        )
        source = RequestFile.objects.create(
            request=request,
            file_name='security_system_sample.xlsx',
            storage_path='core/test_fixtures/work_volume/security_system_sample.xlsx',
            file_category='work_volume_source',
            source_checksum='job-checksum-2',
        )
        order = PaymentOrder.objects.create(
            request=request,
            provider='fake',
            status=PaymentOrder.Status.PAID,
            amount='990.00',
            currency='RUB',
            description='Подготовка ВОР',
            idempotency_key='payment-job-2',
        )
        enqueue_processing_job(request, order, source)

        processed = process_next_job(worker_id='test')

        self.assertIsNotNone(processed)
        processed.refresh_from_db()
        request.refresh_from_db()
        self.assertEqual(processed.status, ProcessingJob.Status.SUCCEEDED)
        self.assertEqual(request.status, ProjectRequest.Status.READY_TO_DELIVER)
        self.assertTrue(DocumentArtifact.objects.filter(request=request, document_type='work_volume_import_xlsx').exists())
        self.assertTrue(GenerationRun.objects.filter(request=request, run_type=GenerationRun.RunType.XLSX_RENDER).exists())
```

- [ ] **Step 2: Run tests to verify failure**

```bash
uv run python manage.py test core.tests.ProcessingJobServiceTests
```

Expected: missing `core.jobs`.

- [ ] **Step 3: Create `core/jobs.py`**

```python
from __future__ import annotations

from django.db import transaction
from django.utils import timezone

from core.models import DocumentArtifact, GenerationRun, PaymentOrder, ProcessingJob, ProjectRequest, RequestFile
from core.services import set_request_status
from core.work_volume_processor import WorkVolumeProcessor


def enqueue_processing_job(request: ProjectRequest, payment_order: PaymentOrder, source_file: RequestFile) -> ProcessingJob:
    if payment_order.status != PaymentOrder.Status.PAID:
        raise ValueError('Нельзя поставить обработку в очередь без оплаченного заказа.')
    checksum = source_file.source_checksum or source_file.storage_path
    key = f'process:{request.id}:{payment_order.id}:{checksum}'
    job, created = ProcessingJob.objects.get_or_create(
        idempotency_key=key,
        defaults={
            'request': request,
            'module_type': request.module_type or 'work_volume_translation',
            'capability': 'work_volume_translation',
        },
    )
    if created:
        set_request_status(
            request,
            ProjectRequest.Status.GENERATION_QUEUED,
            actor_type='system',
            comment=f'Задача обработки ВОР #{job.id} поставлена в очередь.',
        )
    return job


def process_next_job(*, worker_id: str = 'local') -> ProcessingJob | None:
    job = ProcessingJob.objects.filter(
        status=ProcessingJob.Status.QUEUED,
        capability='work_volume_translation',
    ).order_by('created_at').first()
    if not job:
        return None
    return process_job(job, worker_id=worker_id)


@transaction.atomic
def _lock_job(job_id: int, worker_id: str) -> ProcessingJob | None:
    job = ProcessingJob.objects.select_for_update().get(id=job_id)
    if job.status != ProcessingJob.Status.QUEUED:
        return None
    now = timezone.now()
    job.status = ProcessingJob.Status.RUNNING
    job.locked_at = now
    job.locked_by = worker_id
    job.started_at = now
    job.attempt += 1
    job.save(update_fields=['status', 'locked_at', 'locked_by', 'started_at', 'attempt', 'updated_at'])
    set_request_status(
        job.request,
        ProjectRequest.Status.XLSX_RENDERING,
        actor_type='worker',
        actor_id=worker_id,
        comment=f'Worker {worker_id} начал обработку ВОР job #{job.id}.',
    )
    return job


def process_job(job: ProcessingJob, *, worker_id: str = 'local') -> ProcessingJob:
    locked = _lock_job(job.id, worker_id)
    if locked is None:
        job.refresh_from_db()
        return job
    job = ProcessingJob.objects.select_related('request').get(id=job.id)
    request = job.request
    source_file = request.files.filter(file_category='work_volume_source').order_by('-created_at').first()
    if source_file is None:
        return _fail_job(job, 'missing_source_file', 'Не найден исходный файл ВОР.', worker_id)

    run = GenerationRun.objects.create(
        request=request,
        run_type=GenerationRun.RunType.XLSX_RENDER,
        status=GenerationRun.Status.RUNNING,
        prompt_version='work_volume_translation_v1',
        model='deterministic',
        input_payload={
            'source_file_name': source_file.file_name,
            'source_path': source_file.storage_path,
            'capability': 'work_volume_translation',
            'job_id': job.id,
        },
    )
    result = WorkVolumeProcessor().run(request, source_file)
    if result.status == 'failed':
        run.status = GenerationRun.Status.FAILED
        run.error_message = result.error_message
        run.output_payload = result.output_payload
        run.completed_at = timezone.now()
        run.save(update_fields=['status', 'error_message', 'output_payload', 'completed_at', 'updated_at'])
        return _fail_job(job, 'processor_failed', result.error_message, worker_id)

    run.status = GenerationRun.Status.SUCCEEDED
    run.output_payload = result.output_payload
    run.completed_at = timezone.now()
    run.save(update_fields=['status', 'output_payload', 'completed_at', 'updated_at'])
    if result.artifact_path is not None:
        DocumentArtifact.objects.create(
            request=request,
            document_type='work_volume_import_xlsx',
            template_version='vor_import_v1',
            xlsx_path=str(result.artifact_path),
        )
    now = timezone.now()
    job.finished_at = now
    if result.status == 'needs_review':
        job.status = ProcessingJob.Status.NEEDS_REVIEW
        job.error_code = 'quality_gate_review'
        job.error_message = result.error_message
        job.save(update_fields=['status', 'error_code', 'error_message', 'finished_at', 'updated_at'])
        set_request_status(request, ProjectRequest.Status.NEEDS_HUMAN_REVIEW, actor_type='worker', actor_id=worker_id, comment=result.error_message)
    else:
        job.status = ProcessingJob.Status.SUCCEEDED
        job.save(update_fields=['status', 'finished_at', 'updated_at'])
        set_request_status(request, ProjectRequest.Status.READY_TO_DELIVER, actor_type='worker', actor_id=worker_id, comment=f'XLSX ВОР подготовлен. Позиций: {result.items_count}.')
    return job


def _fail_job(job: ProcessingJob, error_code: str, error_message: str, worker_id: str) -> ProcessingJob:
    job.status = ProcessingJob.Status.FAILED
    job.error_code = error_code
    job.error_message = error_message
    job.finished_at = timezone.now()
    job.save(update_fields=['status', 'error_code', 'error_message', 'finished_at', 'updated_at'])
    set_request_status(job.request, ProjectRequest.Status.FAILED, actor_type='worker', actor_id=worker_id, comment=error_message)
    return job
```

- [ ] **Step 4: Create management command `core/management/commands/process_vor_jobs.py`**

```python
from __future__ import annotations

from django.core.management.base import BaseCommand

from core.jobs import process_next_job


class Command(BaseCommand):
    help = 'Process queued Proektory VOR jobs.'

    def add_arguments(self, parser):
        parser.add_argument('--limit', type=int, default=1)
        parser.add_argument('--worker-id', default='management-command')

    def handle(self, *args, **options):
        limit = int(options['limit'])
        worker_id = str(options['worker_id'])
        processed = 0
        for _ in range(limit):
            job = process_next_job(worker_id=worker_id)
            if job is None:
                break
            processed += 1
            self.stdout.write(f'Processed job #{job.id}: {job.status}')
        self.stdout.write(self.style.SUCCESS(f'Processed jobs: {processed}'))
```

- [ ] **Step 5: Run tests and command smoke**

```bash
uv run python manage.py test core.tests.ProcessingJobServiceTests
uv run python manage.py process_vor_jobs --limit 1 --worker-id test-smoke
```

Expected: tests pass; command prints `Processed jobs: 0` when no queued jobs remain.

- [ ] **Step 6: Commit**

```bash
git add core/jobs.py core/management/commands/process_vor_jobs.py core/tests.py
git commit -m "feat: add VOR processing job worker"
```

---

### Task 7: Wire fake payment to enqueue jobs and admin fake-pay command

**Files:**
- Modify: `core/payments/fake.py`
- Modify: `bot/management/commands/runbot.py`
- Modify: `bot/tests.py`

**Interfaces:**
- Produces: `mark_fake_order_paid(..., enqueue=True)` behavior; `/admin_fake_pay <order_id>` command in Telegram bot.
- Consumes: `enqueue_processing_job` from Task 6.

- [ ] **Step 1: Write failing tests**

In `core/tests.py`, extend `FakePaymentProviderTests` or add:

```python
    def test_mark_fake_order_paid_enqueues_processing_job_once(self):
        user = TelegramUser.objects.create(telegram_id=9204, full_name='Клиент')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
        )
        RequestFile.objects.create(
            request=request,
            file_name='security_system_sample.xlsx',
            storage_path='core/test_fixtures/work_volume/security_system_sample.xlsx',
            file_category='work_volume_source',
            source_checksum='checksum-4',
        )
        precheck = precheck_work_volume_file(Path('core/test_fixtures/work_volume/security_system_sample.xlsx'))
        quote = quote_vor_price(precheck)
        order = create_fake_payment_order(request, quote, source_checksum='checksum-4')

        mark_fake_order_paid(order.id, actor_id='admin')
        mark_fake_order_paid(order.id, actor_id='admin')

        self.assertEqual(ProcessingJob.objects.filter(request=request).count(), 1)
```

In `bot/tests.py`, add admin text test after command implementation if direct handler testing is awkward:

```python
from core.models import PaymentOrder, ProcessingJob
from core.payments.fake import create_fake_payment_order
from core.precheck import precheck_work_volume_file
from core.pricing import quote_vor_price
```

- [ ] **Step 2: Run test to verify failure**

```bash
uv run python manage.py test core.tests.FakePaymentProviderTests.test_mark_fake_order_paid_enqueues_processing_job_once
```

Expected: no job created yet.

- [ ] **Step 3: Modify `core/payments/fake.py`**

Import:

```python
from core.jobs import enqueue_processing_job
```

At end of `mark_fake_order_paid`, before return:

```python
    source_file = request.files.filter(file_category='work_volume_source').order_by('-created_at').first()
    if source_file is not None:
        enqueue_processing_job(request, order, source_file)
```

This keeps paid handling idempotent through `enqueue_processing_job`.

- [ ] **Step 4: Add `/admin_fake_pay` command to `bot/management/commands/runbot.py`**

Import:

```python
from core.payments.fake import mark_fake_order_failed, mark_fake_order_paid
```

Add handler near other admin commands:

```python
@router.message(Command('admin_fake_pay'))
async def admin_fake_pay(message: Message) -> None:
    if not _is_admin_telegram_id(message.from_user.id):
        await message.answer('Доступ закрыт. Эта команда только для администратора Проектория.')
        return
    parts = (message.text or '').split(maxsplit=1)
    if len(parts) != 2 or not parts[1].strip().isdigit():
        await message.answer('Формат: /admin_fake_pay <payment_order_id>')
        return
    order = await sync_to_async(mark_fake_order_paid)(int(parts[1].strip()), actor_id=str(message.from_user.id))
    await message.answer(f'Тестовый платёж #{order.id} отмечен как оплаченный. Обработка поставлена в очередь.')
```

Add optional failure command:

```python
@router.message(Command('admin_fake_fail'))
async def admin_fake_fail(message: Message) -> None:
    if not _is_admin_telegram_id(message.from_user.id):
        await message.answer('Доступ закрыт. Эта команда только для администратора Проектория.')
        return
    parts = (message.text or '').split(maxsplit=1)
    if len(parts) != 2 or not parts[1].strip().isdigit():
        await message.answer('Формат: /admin_fake_fail <payment_order_id>')
        return
    order = await sync_to_async(mark_fake_order_failed)(int(parts[1].strip()), actor_id=str(message.from_user.id))
    await message.answer(f'Тестовый платёж #{order.id} отмечен как ошибочный.')
```

- [ ] **Step 5: Run tests and commit**

```bash
uv run python manage.py test core.tests.FakePaymentProviderTests
uv run python manage.py check
```

Expected: pass.

Commit:

```bash
git add core/payments/fake.py bot/management/commands/runbot.py core/tests.py bot/tests.py
git commit -m "feat: enqueue VOR jobs from fake payments"
```

---

### Task 8: Thin VOR Telegram workflow: pre-check → quote → fake payment, no inline processing

**Files:**
- Create: `bot/workflows/__init__.py`
- Create: `bot/workflows/work_volume.py`
- Modify: `bot/telegram_ui.py`
- Modify: `bot/management/commands/runbot.py`
- Modify: `bot/tests.py`

**Interfaces:**
- Produces: `start_work_volume_request(user)`, `save_and_precheck_work_volume_file(...)`, quote/payment message helpers.
- Changes: `receive_work_volume_file` no longer calls `_translate_work_volume` inline.

- [ ] **Step 1: Write failing tests for workflow service**

In `bot/tests.py`, add imports:

```python
from bot.workflows.work_volume import create_work_volume_offer_from_file
```

Add test:

```python
class WorkVolumeProductShellWorkflowTests(TestCase):
    def test_create_work_volume_offer_from_file_creates_request_file_and_payment_order(self):
        user = TelegramUser.objects.create(telegram_id=9501, full_name='Клиент')
        source = Path('core/test_fixtures/work_volume/security_system_sample.xlsx')

        result = create_work_volume_offer_from_file(
            user=user,
            file_name='security_system_sample.xlsx',
            mime_type='application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',
            size=source.stat().st_size,
            storage_path=source,
            telegram_file_id='telegram-file-id',
        )

        self.assertEqual(result.request.status, ProjectRequest.Status.PAYMENT_PENDING)
        self.assertEqual(result.precheck.status, PrecheckStatus.ACCEPTED)
        self.assertEqual(result.quote.status, 'quoted')
        self.assertEqual(result.order.status, PaymentOrder.Status.AWAITING_PAYMENT)
        self.assertEqual(result.request.files.count(), 1)
```

- [ ] **Step 2: Run test to verify failure**

```bash
uv run python manage.py test bot.tests.WorkVolumeProductShellWorkflowTests
```

Expected: missing workflow package.

- [ ] **Step 3: Create `bot/workflows/work_volume.py`**

```python
from __future__ import annotations

import hashlib
from dataclasses import dataclass
from pathlib import Path

from core.models import PaymentOrder, ProjectRequest, RequestFile, TelegramUser
from core.payments.fake import create_fake_payment_order
from core.precheck import PrecheckResult, PrecheckStatus, precheck_work_volume_file
from core.pricing import PriceQuote, quote_vor_price
from core.services import set_request_status


@dataclass(frozen=True)
class WorkVolumeOfferResult:
    request: ProjectRequest
    request_file: RequestFile
    precheck: PrecheckResult
    quote: PriceQuote
    order: PaymentOrder | None


def file_sha256(path: Path) -> str:
    digest = hashlib.sha256()
    with Path(path).open('rb') as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b''):
            digest.update(chunk)
    return digest.hexdigest()


def create_work_volume_offer_from_file(
    *,
    user: TelegramUser,
    file_name: str,
    mime_type: str,
    size: int | None,
    storage_path: Path,
    telegram_file_id: str,
) -> WorkVolumeOfferResult:
    request = ProjectRequest.objects.create(
        user=user,
        request_type=ProjectRequest.RequestType.ESTIMATE,
        module_type='work_volume_translation',
        status=ProjectRequest.Status.AWAITING_FILES,
        package_type='work_volume_translation',
        source_basis='telegram_vor_upload',
        needs_review=True,
    )
    set_request_status(
        request,
        ProjectRequest.Status.PRECHECK_RUNNING,
        actor_type='telegram_user',
        actor_id=str(user.telegram_id),
        comment='Пользователь загрузил файл ВОР; запущен pre-check.',
    )
    checksum = file_sha256(storage_path)
    request_file = RequestFile.objects.create(
        request=request,
        telegram_file_id=telegram_file_id,
        file_name=file_name,
        mime_type=mime_type,
        size=size,
        storage_path=str(storage_path),
        file_category='work_volume_source',
        source_checksum=checksum,
    )
    precheck = precheck_work_volume_file(storage_path)
    quote = quote_vor_price(precheck)
    order = None
    if precheck.status == PrecheckStatus.REJECTED:
        set_request_status(request, ProjectRequest.Status.FILE_REJECTED, actor_type='system', comment=precheck.reject_reason)
    elif precheck.status == PrecheckStatus.MANUAL_ESTIMATE:
        set_request_status(request, ProjectRequest.Status.NEEDS_HUMAN_REVIEW, actor_type='system', comment='Файл ВОР требует ручной оценки перед оплатой.')
    else:
        set_request_status(request, ProjectRequest.Status.OFFER_CREATED, actor_type='system', comment=f'Создано предложение по тарифу {quote.tier}.')
        order = create_fake_payment_order(request, quote, source_checksum=checksum)
    request.refresh_from_db()
    return WorkVolumeOfferResult(request=request, request_file=request_file, precheck=precheck, quote=quote, order=order)
```

Create empty `bot/workflows/__init__.py`.

- [ ] **Step 4: Add UI text helpers in `bot/telegram_ui.py`**

Add:

```python
def work_volume_offer_text(request_id: int, estimated_rows: int, tier: str, amount: object, payment_order_id: int) -> str:
    return (
        f'Файл подходит для подготовки ВОР.\n\n'
        f'Заявка: #{request_id}\n'
        f'Примерно строк: {estimated_rows}.\n'
        f'Тариф: {tier}.\n'
        f'Стоимость: {amount} ₽.\n\n'
        f'Тестовая оплата: администратор может подтвердить её командой /admin_fake_pay {payment_order_id}.\n\n'
        'После оплаты обработка начнётся автоматически. Это подготовка импортной ВОР, не сметная экспертиза.'
    )


def work_volume_rejected_text(reason: str) -> str:
    return f'Файл не подходит для автоматической подготовки ВОР: {reason}\n\nПришли XLSX, CSV или TXT выгрузку ведомости.'


def work_volume_manual_estimate_text(request_id: int, rows: int) -> str:
    return (
        f'Заявка #{request_id} отправлена на ручную оценку.\n\n'
        f'В файле примерно строк: {rows}. Автоматически цену сейчас лучше не назначать.'
    )
```

- [ ] **Step 5: Modify `runbot.py` receive handler**

Import:

```python
from bot.workflows.work_volume import create_work_volume_offer_from_file
from bot.telegram_ui import work_volume_manual_estimate_text, work_volume_offer_text, work_volume_rejected_text
```

In `receive_work_volume_file`, replace lines that create request, store file, call `_translate_work_volume`, send document, and mark delivered with:

```python
    await message.answer('Файл принят. Проверяю структуру и считаю тариф.', reply_markup=ReplyKeyboardRemove())
    user = await _get_or_create_user(message)
    input_path = _work_volume_storage_path(file_name)
    await message.bot.download(telegram_file_id, destination=input_path)
    result = await sync_to_async(create_work_volume_offer_from_file)(
        user=user,
        file_name=file_name,
        mime_type=mime_type,
        size=size,
        storage_path=input_path,
        telegram_file_id=telegram_file_id,
    )
    if result.order is not None:
        await message.answer(
            work_volume_offer_text(
                result.request.id,
                result.precheck.estimated_rows,
                result.quote.tier,
                result.quote.amount,
                result.order.id,
            ),
            reply_markup=MAIN_MENU,
        )
    elif result.precheck.status.value == 'manual_estimate':
        await message.answer(work_volume_manual_estimate_text(result.request.id, result.precheck.estimated_rows), reply_markup=MAIN_MENU)
    else:
        await message.answer(work_volume_rejected_text(result.precheck.reject_reason), reply_markup=MAIN_MENU)
    await state.clear()
```

Do not delete `_translate_work_volume` yet if tests/imports still use it; mark it as legacy or remove in a later cleanup task only after tests pass.

- [ ] **Step 6: Run tests and commit**

```bash
uv run python manage.py test bot.tests.WorkVolumeProductShellWorkflowTests bot.tests.TelegramAdminAccessTests.test_work_volume_translator_is_visible_in_main_menu
uv run python manage.py check
```

Expected: pass.

Commit:

```bash
git add bot/workflows bot/telegram_ui.py bot/management/commands/runbot.py bot/tests.py
git commit -m "feat: route VOR uploads through quote flow"
```

---

### Task 9: Admin/detail visibility for VOR product shell

**Files:**
- Modify: `bot/management/commands/runbot.py`
- Modify: `bot/tests.py`
- Modify: `core/admin.py` if Task 2 admin display needs improvement after real fields exist.

**Interfaces:**
- Produces: admin request detail that includes module type, payment status, job status, artifact path/warnings.

- [ ] **Step 1: Write failing admin detail test**

In `bot/tests.py`:

```python
class WorkVolumeAdminDetailTests(TestCase):
    @override_settings(PROEKTORY_ADMIN_TELEGRAM_IDS={442593579})
    def test_admin_request_detail_shows_payment_and_job_for_work_volume(self):
        user = TelegramUser.objects.create(telegram_id=442593579, full_name='Иван', role=TelegramUser.Role.ADMIN)
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
        )
        order = PaymentOrder.objects.create(
            request=request,
            provider='fake',
            status=PaymentOrder.Status.AWAITING_PAYMENT,
            amount='990.00',
            currency='RUB',
            description='Подготовка ВОР',
            idempotency_key='admin-payment-1',
        )
        ProcessingJob.objects.create(
            request=request,
            module_type='work_volume_translation',
            capability='work_volume_translation',
            status=ProcessingJob.Status.QUEUED,
            idempotency_key='admin-job-1',
        )

        text = _admin_request_detail_text(442593579, request.id)

        self.assertIn('Модуль: work_volume_translation', text)
        self.assertIn(f'Платёж #{order.id}: fake — awaiting_payment — 990.00 RUB', text)
        self.assertIn('Задача обработки:', text)
        self.assertIn('queued', text)
```

- [ ] **Step 2: Run test to verify failure**

```bash
uv run python manage.py test bot.tests.WorkVolumeAdminDetailTests
```

Expected: missing payment/job lines.

- [ ] **Step 3: Modify `_admin_request_detail_text` in `runbot.py`**

In query prefetch add:

```python
'payment_orders', 'processing_jobs', 'documents'
```

After base lines add:

```python
        f'Модуль: {request.module_type or request.package_type or request.request_type}',
```

After latest generation block, add:

```python
    latest_order = request.payment_orders.order_by('-created_at').first()
    if latest_order:
        lines.extend([
            '',
            f'Платёж #{latest_order.id}: {latest_order.provider} — {latest_order.status} — {latest_order.amount} {latest_order.currency}',
        ])
    latest_job = request.processing_jobs.order_by('-created_at').first()
    if latest_job:
        lines.extend([
            '',
            'Задача обработки:',
            f'#{latest_job.id} — {latest_job.capability} — {latest_job.status} — попытка {latest_job.attempt}',
        ])
        if latest_job.error_message:
            lines.append(f'Ошибка job: {latest_job.error_message[:700]}')
    latest_artifact = request.documents.order_by('-version', '-created_at').first()
    if latest_artifact and latest_artifact.xlsx_path:
        lines.append(f'XLSX: {latest_artifact.xlsx_path}')
```

- [ ] **Step 4: Run tests and commit**

```bash
uv run python manage.py test bot.tests.WorkVolumeAdminDetailTests bot.tests.TelegramAdminAccessTests
```

Expected: pass.

Commit:

```bash
git add bot/management/commands/runbot.py bot/tests.py core/admin.py
git commit -m "feat: show VOR payment and job state to admins"
```

---

### Task 10: End-to-end fake-payment service test and documentation update

**Files:**
- Modify: `core/tests.py`
- Modify: `README.md`
- Modify: `IMPLEMENTATION_PROGRESS.md`

**Interfaces:**
- Produces: documented local smoke path for ВОР fake-payment flow.

- [ ] **Step 1: Add end-to-end service test**

In `core/tests.py` add:

```python
class WorkVolumeFakePaymentEndToEndTests(TestCase):
    def test_vor_fake_payment_to_job_to_artifact_end_to_end(self):
        user = TelegramUser.objects.create(telegram_id=9601, full_name='Клиент')
        source = Path('core/test_fixtures/work_volume/security_system_sample.xlsx')
        request = ProjectRequest.objects.create(
            user=user,
            request_type=ProjectRequest.RequestType.ESTIMATE,
            module_type='work_volume_translation',
            package_type='work_volume_translation',
            status=ProjectRequest.Status.AWAITING_FILES,
        )
        checksum = 'e2e-checksum'
        RequestFile.objects.create(
            request=request,
            file_name='security_system_sample.xlsx',
            storage_path=str(source),
            file_category='work_volume_source',
            source_checksum=checksum,
        )
        quote = quote_vor_price(precheck_work_volume_file(source))
        order = create_fake_payment_order(request, quote, source_checksum=checksum)

        mark_fake_order_paid(order.id, actor_id='admin')
        job = process_next_job(worker_id='e2e-test')

        request.refresh_from_db()
        self.assertIsNotNone(job)
        self.assertEqual(request.status, ProjectRequest.Status.READY_TO_DELIVER)
        artifact = DocumentArtifact.objects.get(request=request, document_type='work_volume_import_xlsx')
        self.assertTrue(Path(artifact.xlsx_path).exists())
```

- [ ] **Step 2: Run e2e test**

```bash
uv run python manage.py test core.tests.WorkVolumeFakePaymentEndToEndTests
```

Expected: pass.

- [ ] **Step 3: Update `README.md` VOR section**

In the Telegram bot polling / ВОР paragraph, add local fake-payment flow:

```markdown
### ВОР fake-payment worker flow локально

ВОР end-to-end в dev-режиме использует fake payment provider:

1. Пользователь выбирает `Подготовить ВОР для импорта`.
2. Загружает XLSX/CSV/TXT.
3. Бот делает pre-check и показывает тестовую оплату `/admin_fake_pay <payment_order_id>`.
4. Админ подтверждает тестовую оплату командой в Telegram.
5. Заявка ставится в очередь обработки.
6. Worker запускается командой:

```bash
uv run python manage.py process_vor_jobs --limit 5
```

7. Результат сохраняется как `DocumentArtifact`; выдача пользователю через Telegram delivery будет отдельным следующим шагом, если она ещё не автоматизирована.
```

- [ ] **Step 4: Update `IMPLEMENTATION_PROGRESS.md`**

Under Stage 10, add completed implementation slice:

```markdown
### Этап 10.1 — Product shell v0 для ВОР

- [x] Добавлен module registry.
- [x] Добавлены модели PaymentOrder/PaymentEvent/ProcessingJob.
- [x] Добавлен pre-check ВОР до оплаты.
- [x] Добавлен S/M/L pricing quote для ВОР.
- [x] Добавлен fake payment provider.
- [x] Добавлена очередь ProcessingJob и management worker `process_vor_jobs`.
- [x] ВОР обработка вынесена из Telegram handler в job boundary.
- [x] Добавлен quality gate перед delivery.

Следующий шаг:

- [ ] Автоматизировать Telegram delivery после worker completion или сделать admin resend action.
- [ ] Создать большой skill `proektory-vor-operator` и прогнать case scorecards.
```

- [ ] **Step 5: Full verification**

Run:

```bash
uv run python manage.py test
uv run python manage.py check
uv run python manage.py makemigrations --check --dry-run
git diff --check
```

Expected:

- all tests pass;
- system check OK;
- no migration drift;
- no whitespace errors.

- [ ] **Step 6: Commit**

```bash
git add core/tests.py README.md IMPLEMENTATION_PROGRESS.md
git commit -m "docs: document VOR fake payment worker flow"
```

---

## Self-Review

### Spec coverage

Covered:

- Module registry and module routing.
- Pre-check before payment.
- Pricing quote shape.
- Fake payment first.
- Idempotent paid handling.
- Processing job shell.
- Deterministic VOR processor behind capability boundary.
- Quality gate before delivery.
- Telegram handler no longer does full processing inline.
- Admin visibility for payment/job/artifact state.

Deferred intentionally:

- Real payment provider: requires Ivan's legal/provider decision.
- Hermes/big skill integration: requires `proektory-vor-operator` creation and case scorecards.
- Fully automatic Telegram delivery after worker completion: either next small plan or included after job shell is stable; this plan stores artifacts and gives admin visibility first.
- TЗ module changes: explicitly non-goal.

### Placeholder scan

The plan has no unresolved placeholder markers or unspecified implementation steps. Open business decisions are named as deferred because they require Ivan/provider decisions, not engineering guesswork.

### Type consistency

Interfaces are consistent across tasks:

- `module_type='work_volume_translation'`.
- `PrecheckResult.status` uses `PrecheckStatus` enum.
- `PriceQuote.status` uses string literals.
- `PaymentOrder.Status.PAID` gates `enqueue_processing_job`.
- `ProcessingJob` owns worker lifecycle.
- `WorkVolumeProcessor.run()` returns `CapabilityResult`.

## Execution handoff

Plan complete and saved to `docs/superpowers/plans/2026-06-19-vor-product-shell.md`.

Two execution options:

1. **Subagent-Driven (recommended)** — dispatch a fresh subagent per task, review between tasks, safer for the model/migration split.
2. **Inline Execution** — execute tasks in this session using `superpowers:executing-plans`, with commits after each task.

My recommendation: **Inline Execution for Tasks 1–3**, then reassess. These are small and foundational; delegation starts paying off from models/jobs onward.
