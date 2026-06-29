# Current State — Проекторий

Дата snapshot: 2026-06-29

## Verdict

Проекторий уже имеет основу продуктового backend-сервиса заявок, но ещё не является production-grade workflow system. Самый зрелый модуль сейчас — **ВОР для импорта**. ТЗ-модуль существует, но временно менее приоритетен.

## Реализовано

### Product shell

- Django-проект `smeta-service`.
- Telegram bot как основной пользовательский вход.
- Django Admin / внутренний слой для просмотра.
- Основные доменные сущности:
  - `TelegramUser`;
  - `ProjectRequest`;
  - `RequestAnswer`;
  - `RequestFile`;
  - `GenerationRun`;
  - `DocumentArtifact`;
  - `StatusEvent`;
  - `PaymentOrder` / fake payment;
  - `ProcessingJob`;
  - `OperationalEvent`.

### Design Assignment / ТЗ

- Анкета Telegram/FSM.
- Сохранение ответов.
- Генерация deterministic DOCX по шаблону.
- Загрузка исходных файлов.
- Сводка и редактирование ответов.
- ТЗ-кнопка временно скрыта в UX, чтобы не смешивать фокус с ВОР.

### ВОР для импорта

- Intake XLSX/CSV/TXT.
- Pre-check.
- Quote tiers / fake payment / free access для теста.
- Job processing.
- XLSX renderer по import-template.
- Section rows preservation.
- Additive row folding.
- Humanized naming rules.
- Quality gate:
  - workbook opens;
  - expected sheet exists;
  - row count;
  - action-prefixes;
  - forbidden leftovers;
  - negative quantity checks.

### Hermes / Макар

- Отдельный Hermes profile `proektory`.
- Worker adapter запускает Hermes CLI в one-shot mode.
- Skill allowlist для `smeta-vor-humanizer`.
- Protected skill path guard.
- Runtime contract: Макар — internal worker, не публичный агент.
- Prompt-injection pre-scan до запуска worker-а.

## Текущая рабочая форма исполнения ВОР

Стабильный путь сейчас:

```text
Backend парсит Excel
  → Макар/Hermes получает compact JSON строк
  → Макар делает semantic normalization по skill `smeta-vor-humanizer`
  → Backend рендерит XLSX по canonical template
  → Backend quality gate
  → Telegram delivery
```

Это не идеальный финал, но это стабильнее, чем свободный full-agent artifact mode.

## Известные риски / gaps

- Нет полноценного job locking через DB transaction/select_for_update.
- Telemetry местами всё ещё может маркировать engine как deterministic, хотя используется Hermes.
- JSON schema ответа Макара требует ужесточения.
- `needs_review` должен стать штатным статусом row/action protocol.
- `file,terminal,--yolo` — широкий blast radius; нужен sandbox/ограниченные tools/action runner.
- Prompt-injection scanner эвристический, не абсолютная защита.
- Job processing местами ещё близок к Telegram runtime, а должен быть отдельным worker-процессом.

## Canonical docs внутри этого пакета

- `docs/source-project-docs/HERMES_SKILL_INTEGRATION_PLAN.md`
- `docs/source-project-docs/docs__plans__PROEKTORY_MODULE_ARCHITECTURE.md`
- `docs/source-project-docs/docs__plans__VOR_TRANSLATION_PRODUCT_CONTRACT.md`
- `docs/source-project-docs/docs__plans__PROEKTORY_VOR_OPERATOR_SKILL_SPEC.md`
- `docs/research/agent-worker-research-report.md`
