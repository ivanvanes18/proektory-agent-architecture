# Executive Brief for Reviewers

Дата: 2026-06-29

## Зачем этот пакет

Нужен внешний или повторный внутренний архитектурный разбор Проектория: не “посмотрите красивую идею”, а **проверьте, можно ли из этого сделать надёжный сервис**.

Проекторий — продуктовый контур для приёма заявок, файлов, оплаты/доступа, обработки проектно-сметных документов и выдачи результата. Внутренний исполнитель — AI-agent Макар на Hermes profile `proektory`, который должен работать как оператор вместо человека, но не быть публичным клиентским чатом.

## Главный вопрос

Как правильно соединить:

```text
Telegram/site product service
  + Django backend / заявки / файлы / статусы / платежи
  + internal AI executor Makar
  + Hermes skills / smeta-vor-humanizer
  + artifacts / quality gate / review
```

чтобы это было:

- стабильно;
- проверяемо;
- безопасно;
- расширяемо на новые модули;
- не превращалось в свободный чат с агентом;
- не расходилось с логикой skill-а.

## Current architecture verdict

Правильное направление:

```text
Client → Proektory bot/site → Django job → Makar/Hermes internal worker → skill/action → artifact → QC → delivery
```

Неправильное направление:

```text
Client → direct Makar/Hermes public bot → free prompt → tools/files → hope
```

## Что уже работает лучше всего

Самый стабильный проверенный ВОР-контур сейчас — **bounded protocol**:

```text
Django parses XLSX
  → sends compact rows JSON to Makar
  → Makar semantically normalizes names according to smeta-vor-humanizer
  → Django renders canonical XLSX
  → quality gate validates
  → Telegram delivers
```

Это не финальный идеал, но это самый надёжный текущий путь.

## Главная нерешённая архитектурная развилка

### Option A — bounded agent protocol

Agent принимает уже подготовленные данные и возвращает semantic decisions. Backend владеет парсингом, rendering и QC.

Плюсы: быстро, проверяемо, меньше зависаний.
Минусы: риск, что часть skill-логики фактически живёт в Django.

### Option B — executable skill action

Skill package сам содержит action runner:

```bash
prepare_vor.py --input input.xlsx --output-dir output --json
```

Плюсы: skill становится canonical implementation.
Минусы: нужно проектировать action API, тесты, packaging, sandbox.

### Current recommendation

Short term: stabilize Option A as explicit action `work_volume.prepare_vor`.
Long term: migrate to Option B once action runner is mature.

## What reviewers should challenge

1. Достаточно ли bounded protocol соответствует идее “Макар исполняет skill”, или это уже скрытый deterministic сервис?
2. Где должен жить canonical VOR logic: в Django, в skill scripts, или в отдельном package?
3. Как безопасно дать agent tools без `--yolo`/wide terminal blast radius?
4. Нужно ли использовать Hermes API Runs вместо CLI one-shot?
5. Где провести границу между public client UX and internal operator console?
6. Какой минимальный production path для первых тестовых пользователей?
