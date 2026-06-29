# Proektory Payment Flow Spec

Дата: 2026-06-19

Связанные документы:

- `docs/plans/VOR_END_TO_END_ROADMAP.md`
- `docs/plans/PROEKTORY_MODULE_ARCHITECTURE.md`
- `docs/plans/PROEKTORY_VOR_OPERATOR_SKILL_SPEC.md`

## Verdict

Оплата должна быть отдельным продуктовым контуром, а не текстом в Telegram и не прямым вызовом конкретной платёжки.

Сначала реализуем fake/test provider и полный end-to-end flow. Реальную платёжку подключаем после выбора юридической схемы и провайдера.

## Goals

- До обработки платного ВОР должна быть оплаченная заявка.
- Неразборный файл не должен доходить до оплаты.
- Повторный webhook/click не должен создавать дубль обработки.
- Payment provider можно заменить без переписывания bot/product flow.
- Админ видит состояние оплаты и причину проблем.

## Non-goals for first implementation

- Real money on day one.
- Fiscal receipt implementation before legal/provider decision.
- Native Telegram Payments unless BotFather/provider route is confirmed.
- Automatic refund UI in first fake-provider phase.
- Complex subscriptions or balance system.

## Payment lifecycle

```text
precheck accepted
  -> quote created
  -> payment order created
  -> awaiting payment
  -> provider event: paid
  -> request paid
  -> processing job queued
```

Failure/edge paths:

```text
provider event: failed/cancelled
  -> payment_failed
  -> user can retry payment or upload another file

provider event duplicate paid
  -> no-op, existing job reused

processing impossible after payment
  -> needs_operator_review or failed + refund/manual support policy
```

## PaymentOrder model

Recommended model:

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
```

Important constraints:

- only one active awaiting/paid order per request attempt;
- `idempotency_key` unique;
- `external_payment_id` indexed;
- raw provider payload must be redacted before storage if it can contain secrets.

## PaymentEvent model (optional but recommended)

If provider webhooks are integrated, store events separately:

```python
class PaymentEvent(TimestampedModel):
    order = models.ForeignKey(PaymentOrder, on_delete=models.CASCADE, related_name='events')
    provider = models.CharField(max_length=64)
    event_type = models.CharField(max_length=80)
    external_event_id = models.CharField(max_length=255, blank=True)
    payload = models.JSONField(default=dict, blank=True)
    processed_at = models.DateTimeField(null=True, blank=True)
    processing_error = models.TextField(blank=True)
```

This helps debug duplicate webhook and reconciliation issues.

## Provider interface

Recommended files:

```text
core/payments/base.py
core/payments/fake.py
core/payments/yookassa.py  # later
```

Base types:

```python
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

## FakePaymentProvider

Purpose: build and test the complete product flow before real money.

Behavior:

- `create_payment` returns local fake URL or Telegram command token;
- `mark_paid(order_id)` service simulates provider success;
- duplicate `mark_paid` is safe;
- fake provider can simulate failure/cancel.

Possible local UX:

```text
Bot shows:
Оплата в тестовом режиме: /fake_pay <order_id>
```

Or admin-only command:

```text
/admin_fake_pay <order_id>
```

For closed dev, admin-only is safer.

## User-facing ВОР payment flow

### Accepted file

```text
Файл подходит для подготовки ВОР.

Примерно строк: 128.
Тариф: Средний.
Стоимость: X ₽.

После оплаты подготовлю XLSX “Вариант для импорта”.
Это не сметная экспертиза и не проверка объёмов.
```

### Awaiting payment

```text
Заявка #{id} ожидает оплату.
После оплаты обработка начнётся автоматически.
```

### Paid

```text
Оплата получена. Готовлю ВОР, обычно это занимает несколько минут.
```

### Payment failed/cancelled

```text
Оплата не прошла. Можно попробовать ещё раз или загрузить другой файл.
```

## Idempotency rules

### Payment creation

Use deterministic idempotency key per request attempt:

```text
payment:{request_id}:{source_file_checksum}:{quote_version}
```

If the same request/file/quote asks for payment again, return existing active order.

### Paid event

On paid event:

1. Find order by `external_payment_id` or fake id.
2. If order already `PAID`, do not mutate except store event if new.
3. Mark order paid atomically.
4. Mark request paid.
5. Enqueue processing job with key:

```text
process:{request_id}:{payment_order_id}:{source_file_checksum}
```

6. If job already exists, reuse it.

## Request status mapping

| Payment state | Request status |
|---|---|
| quote created | `offer_created` if added; otherwise status event + `payment_pending` only after order |
| awaiting payment | `payment_pending` |
| paid | `paid` then `generation_queued` after job creation |
| failed/cancelled | `payment_failed` if added; otherwise `payment_pending` with event/comment |
| refunded | `refunded` if added; otherwise `cancelled` with payment event |

Recommended minimal new statuses:

- `OFFER_CREATED`
- `PAYMENT_FAILED`
- optionally `REFUNDED`

## Provider selection notes

Open decision for Ivan:

- legal status: ИП/ООО/самозанятый;
- provider: YooKassa / CloudPayments / Robokassa / other;
- payment links vs native Telegram Payments;
- receipt/fiscalization path under 54-ФЗ;
- refund policy.

Product recommendation:

- implement fake provider first;
- design real provider adapter around payment links + webhooks;
- choose native Telegram Payments only after BotFather confirms provider route for the selected bot/account.

## Refund / failed processing policy

Before real payment launch, define public policy.

Recommended v1 policy:

| Case | Policy |
|---|---|
| File rejected by pre-check | no payment taken |
| Provider payment failed | user can retry |
| Processing server error | retry automatically, then operator review |
| File impossible after payment | manual review or refund |
| User uploaded wrong file before processing | one replacement allowed |
| User dislikes valid result | manual support, not automatic refund |

This policy must be reflected in admin/operator notes before public testers.

## Admin requirements

Admin should see:

- order id;
- request id;
- amount/currency;
- provider;
- payment status;
- external payment id;
- payment URL;
- pricing payload;
- webhook/event history;
- whether processing job was created.

Admin actions v1:

- mark fake order paid;
- mark fake order failed/cancelled;
- copy payment link;
- inspect events;
- manually enqueue processing only if order is paid.

Real refund action can be documented first, implemented later.

## Security requirements

- Provider credentials only in `.env`.
- Webhook endpoint verifies provider signature when available.
- Webhook handler must not trust user-supplied order ids without provider validation.
- Payment payloads stored with secret fields redacted.
- Fake payment commands admin-only.
- Do not log full provider auth headers.

## Testing strategy

Unit tests:

- create fake order;
- duplicate create returns/reuses active order;
- fake paid event marks order paid;
- duplicate paid event creates one processing job;
- failed/cancelled event does not enqueue job;
- unpaid request cannot enqueue job;
- pricing payload stored.

Integration tests:

- ВОР file accepted → quote → fake order → fake pay → job queued;
- bad file rejected before any payment order;
- paid order visible in admin/detail text or admin model.

Manual smoke:

```text
/start
→ Подготовить ВОР для импорта
→ upload XLSX
→ see quote
→ admin fake-pay
→ job queued/processed
→ receive XLSX
```

## Real provider implementation checklist

Before implementing real provider:

1. Ivan chooses provider and legal route.
2. Sandbox credentials are available in `.env`.
3. Provider docs are checked fresh.
4. Webhook public URL exists for dev/staging.
5. Minimal receipt/fiscalization requirement is decided.
6. Refund policy is approved.

Acceptance for real provider:

- sandbox payment link opens;
- sandbox paid webhook updates order;
- duplicate webhook safe;
- cancelled/failed status safe;
- no secrets in git;
- admin can trace payment → job.
