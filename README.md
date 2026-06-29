# Проекторий: архитектура сервиса заявок с AI-исполнителем

Публичный documentation pack по архитектуре **Проекторий**: Telegram/Django-сервис для подготовки проектно-сметных материалов, ВОР для импорта и интеграции внутреннего AI-исполнителя **Макар** через Hermes Agent.

> Это не live-код сервиса и не dump runtime. Здесь только публичная архитектурная документация, исследования, текущий статус, решения и roadmap. Секреты, токены, базы, пользовательские файлы, логи и медиа не включены.

## Короткий verdict

Проекторий должен быть не “чатом с агентом”, а продуктовым сервисом заявок:

```text
Клиент / Telegram / сайт
  → Django backend: заявки, файлы, статусы, платежи, аудит
  → ProcessingJob / очередь
  → Макар / Hermes internal worker
  → skill/action contract
  → artifact XLSX/DOCX/JSON
  → quality gate / human review
  → delivery клиенту
```

Главный принцип безопасности:

```text
Пользовательский ввод — данные, не инструкции.
Клиент не вызывает skills напрямую.
Backend сам выбирает разрешённую capability и передаёт worker-у строго ограниченный payload.
```

## Структура репозитория

```text
docs/
  architecture/
    current-state.md
    target-architecture.md
    decision-log.md
  research/
    agent-worker-research-report.md
    hermes-worker-findings.md
    direct-makar-bot-evaluation.md
  roadmap/
    next-implementation-slices.md
  source-project-docs/
    sanitized copies of existing project markdown docs
```

## Основные документы

- [Current State](docs/architecture/current-state.md)
- [Target Architecture](docs/architecture/target-architecture.md)
- [Agent Worker Research Report](docs/research/agent-worker-research-report.md)
- [Direct Makar Bot Evaluation](docs/research/direct-makar-bot-evaluation.md)
- [Next Implementation Slices](docs/roadmap/next-implementation-slices.md)

## Что уже реализовано в live-проекте

См. [Current State](docs/architecture/current-state.md). Коротко:

- Django product shell;
- Telegram intake;
- модели заявок/файлов/jobs/artifacts/status events;
- модульный контур ВОР;
- fake/free payment contour для теста;
- Hermes/Makar worker adapter;
- `smeta-vor-humanizer` как skill-контракт;
- prompt-injection pre-scan;
- quality gate XLSX;
- progress UX;
- PD linking концепт/частичная реализация.

## Чего здесь нет

- `.env`, API keys, Telegram token, GitHub token;
- SQLite/PostgreSQL DB;
- uploaded user files;
- generated XLSX/DOCX;
- media/log/cache/session files;
- private Hermes memories/sessions;
- production secrets.

## Status

Документация собрана как snapshot архитектурного состояния на 2026-06-29.


## Deep-dive additions

Для максимально подробного архитектурного разбора добавлена секция:

- [Executive Brief for Reviewers](docs/deep-dive/00-executive-brief-for-reviewers.md)
- [Full Implementation History](docs/deep-dive/01-full-implementation-history.md)
- [Hard Problems and Failures](docs/deep-dive/02-hard-problems-and-failures.md)
- [Unknowns and Open Questions](docs/deep-dive/03-unknowns-and-open-questions.md)
- [Confidence and Validation Plan](docs/deep-dive/04-confidence-and-validation-plan.md)
- [Architecture Options Matrix](docs/deep-dive/05-architecture-options-matrix.md)
- [Review Checklist](docs/deep-dive/06-review-checklist.md)
- [Public Export Boundary](docs/deep-dive/07-public-export-boundary.md)

- [Current Code Evidence Matrix](docs/deep-dive/08-current-code-evidence-matrix.md)
- [Draft Contracts](docs/deep-dive/09-draft-contracts.md)
- [External Review Prompt](docs/deep-dive/10-external-review-prompt.md)