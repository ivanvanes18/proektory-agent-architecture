# Full Implementation History — что было сделано

Это не git log, а человеческая карта работ по Проекторию.

## Phase 0 — Product foundation

Создан Django-проект `smeta-service` как backend сервиса подготовки проектно-сметных материалов.

Реализованы базовые сущности:

- `TelegramUser`;
- `ProjectRequest`;
- `RequestAnswer`;
- `RequestFile`;
- `DocumentTemplate`;
- `TemplateSection`;
- `GeneratedSection`;
- `GenerationRun`;
- `DocumentArtifact`;
- `StatusEvent`.

Созданы:

- product plan;
- template-to-questionnaire map;
- deterministic DOCX renderer;
- skeleton Telegram bot;
- seed типовой формы ТЗ.

## Phase 1 — Telegram-only design assignment flow

Сделано:

- `/start`;
- сценарий “Задание на проектирование”;
- FSM questionnaire;
- сохранение ответов;
- загрузка файлов;
- сводка;
- редактирование ответов кнопками;
- генерация DOCX;
- отправка DOCX в Telegram;
- базовый product polish вопросов/кнопок.

Ограничение: ТЗ-модуль сейчас не главный фокус. Он существует, но не является зрелым AI-backed module.

## Phase 2 — Hermes as internal worker decision

Архитектурное решение от 2026-06-14:

```text
Проекторий = Django + Telegram product backend
Hermes/Makar = closed internal worker
Client does not call skills directly
Backend chooses allowed capability
Worker returns structured JSON
Backend validates and delivers
```

Созданы/обсуждены:

- `HERMES_SKILL_INTEGRATION_PLAN.md`;
- профиль Hermes `proektory`;
- ограничения profile/toolsets/memory;
- first capability ideas.

## Phase 3 — Module architecture

Решение: Проекторий должен стать модульной системой услуг, а не ботом с разрозненными кнопками.

Canonical flow:

```text
module selection → intake → pre-check → offer/payment → processing job → artifact → delivery/admin
```

Первый коммерческий модуль: ВОР для импорта.

Созданы/описаны:

- `ModuleDefinition`;
- `work_volume_translation`;
- `design_assignment` as paused module;
- payment flow;
- job processor;
- quality gates.

## Phase 4 — VOR product shell

Реализовано:

- upload XLSX/CSV/TXT;
- pre-check;
- quote tiers;
- fake payment;
- free access for testing;
- `ProcessingJob`;
- management command for job processing;
- delivery back to Telegram;
- progress UX;
- quality gate.

## Phase 5 — Align Proektory VOR output with smeta-vor-humanizer

Проблема: прямой skill output и Проекторий output расходились.

Что делали:

- расширяли action prefixes;
- усиливали forbidden leftovers checks;
- исправляли false positives;
- добавляли handling additive norm rows;
- добавляли landscaping rules;
- тестировали на реальных XLSX;
- переносили logic/contract ближе к `smeta-vor-humanizer`.

## Phase 6 — Real ODI regression

Проблема: реальные файлы ОДИ теряли section rows, потому что section detection смотрел не туда.

Fix:

- section detection in column A as well as expected locations;
- mass leftover cleanup for patterns like `(масса до 5 кг)`;
- regression test on real ODI file;
- bot restart.

## Phase 7 — PD linking

Добавлен source-backed PD linking concept:

- `PDIndex`;
- `PDSheet`;
- link work volume rows to PD sheets;
- XLSX output columns for PD reference/file/sheet numbers;
- no guessing without source-backed index.

Ограничение: automated PDF/PD extraction is not fully solved.

## Phase 8 — Architecture research and current correction

Проведено исследование:

- Hermes profile/skills/API/one-shot/runs;
- general agent-worker patterns;
- current Proektory code audit;
- direct Makar bot evaluation.

Вывод:

```text
Direct public Makar bot is not recommended.
Internal Makar worker/operator is recommended.
Bounded action/artifact contract is required.
```
