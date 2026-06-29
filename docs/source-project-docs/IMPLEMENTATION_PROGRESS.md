# Implementation Progress

Дата старта реализации: 2026-06-11

## Фаза 0 — Product Foundation

### Сделано

- [x] Создан проектный каталог `smeta-service`.
- [x] Инициализирован git-репозиторий.
- [x] Создан `PRODUCT_PLAN_v1.md`.
- [x] Создан `TEMPLATE_TO_QUESTIONNAIRE_MAP_v1.md` — карта “раздел ТЗ → вопросы анкеты”.
- [x] Создан Django-проект `config`.
- [x] Созданы приложения:
  - `core` — доменная модель продукта;
  - `bot` — Telegram-интерфейс;
  - `documents` — рендер документов.
- [x] Подключены зависимости через `uv`:
  - Django;
  - aiogram;
  - python-docx;
  - openpyxl;
  - psycopg;
  - redis;
  - rq;
  - pydantic-settings.
- [x] Настроены базовые env-настройки Django.
- [x] Созданы модели:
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
- [x] Создана Django Admin-конфигурация для основных сущностей.
- [x] Создан seed типовой формы ТЗ: `seed_design_template`.
- [x] Загружены 38 разделов шаблона ТЗ в БД.
- [x] Создан deterministic DOCX renderer для таблицы ТЗ.
- [x] Создан skeleton Telegram-бота:
  - `/start`;
  - сценарий `Задание на проектирование`;
  - создание заявки ТЗ в БД.
- [x] Создан `README.md` с локальным запуском.
- [x] Создан repo-local `AGENTS.md`.

### Проверено

- [x] `uv run python manage.py makemigrations core` — миграция создана.
- [x] `uv run python manage.py migrate` — миграции применены.
- [x] `uv run python manage.py seed_design_template` — 38 разделов посеяны.
- [x] `uv run python manage.py check` — ошибок Django system check нет.
- [x] `uv run python manage.py makemigrations --check --dry-run` — незакоммиченных миграций нет.
- [x] `uv run python manage.py test` — 2 теста проходят.
- [x] Пробный DOCX renderer создаёт файл `media/test_outputs/sample_design_assignment.docx` локально.

## Следующий этап

### Этап 2 — Questionnaire FSM для ТЗ

Коррекция от 2026-06-11:

- сначала полностью реализуем только модуль `Задание на проектирование`;
- отдельный сметный блок / сметный расчёт не реализуем до завершения ТЗ;
- сметные разделы внутри типового ТЗ остаются частью шаблона ТЗ: это не отдельный модуль смет, а требования к подготовке сметной документации в составе задания;
- от предоставленного шаблона ТЗ не отходим.

Нужно сделать:

- [x] Спроектировать FSM-группы анкеты ТЗ по `TEMPLATE_TO_QUESTIONNAIRE_MAP_v1.md`.
- [x] Реализовать базовый блок анкеты ТЗ:
  - объект;
  - адрес;
  - заказчик;
  - источник финансирования;
  - стадия;
  - сроки.
- [x] Реализовать блок исходных документов.
- [x] Реализовать блок территории и ограничений.
- [x] Реализовать блок проектных решений.
- [x] Реализовать блок требований к сметной документации внутри ТЗ.
- [x] Сохранять ответы в `RequestAnswer`.
- [x] Сделать “Показать сводку”.
- [x] Сделать подтверждение заявки.
- [x] Добавить status events при смене статуса.
- [x] После подтверждения заполнять `GeneratedSection` для всех 38 разделов шаблона ТЗ по ответам анкеты.
- [x] После подтверждения рендерить DOCX по типовой таблице и сохранять `DocumentArtifact`.
- [x] Отправлять сформированный DOCX пользователю в Telegram.

### Проверено после Этапа 2

- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py test` — 3 теста проходят.

## Следующий этап

### Этап 3 — Улучшение заполнения разделов ТЗ

Нужно сделать:

- [x] Заменить технические строки `field_key: value` на нормальные формулировки для каждого раздела ТЗ.
- [ ] Добавить правила применимости для ключевых разделов: ОКН, МГН, инженерные системы, демонстрационные материалы, BIM, НИОКР, СТУ.
- [x] Добавить обработку файлов Telegram и привязку приложений к заявке.
- [ ] Добавить экспертную страницу/админ-действие для ручной правки `GeneratedSection` перед выдачей.

## Этап 4 — Product demo для первичного просмотра

Сделано:

- [x] Создан браузерный демо-экран `http://127.0.0.1:8000/`.
- [x] В демо-форму подставлены реалистичные тестовые данные по благоустройству.
- [x] Пользователь может изменить ответы и сформировать черновик ТЗ без Telegram-токена.
- [x] После отправки показывается результат: качество данных, ответы, предпросмотр разделов, скачивание DOCX.
- [x] Добавлена ссылка на экспертный просмотр в админке.
- [x] Добавлен `SECURITY_BASELINE_v1.md`.
- [x] Добавлены базовые secure settings: admin path через env, secure cookies/HSTS для production, лимиты входящих данных, безопасная отдача DOCX только из media.

Что смотреть Ивану:

- понятность анкеты;
- порядок вопросов;
- достаточно ли данных для ТЗ;
- где формулировки звучат не как реальное ТЗ;
- какие разделы лишние/не хватает;
- как должен вести себя экспертный этап.

## Этап 5 — Telegram-only пользовательский путь

Сделано:

- [x] Зафиксировано правило продукта: пользователь взаимодействует только через Telegram; веб/админка — внутренний слой.
- [x] В боте после анкеты появилась сводка с действиями.
- [x] Пользователь может изменить любой ответ через Telegram-кнопки.
- [x] Пользователь может прикрепить файлы/фото как исходные материалы.
- [x] Пользователь может сформировать DOCX и получить его в Telegram.
- [x] Пользователь может отправить заявку специалисту на проверку без перехода на сайт.

Следующий шаг:

- [ ] Внутренняя экспертная очередь: специалист видит заявки, правит спорные разделы, выдаёт финальную версию в Telegram.

## Этап 6 — Первый product-polish Telegram-flow

Сделано:

- [x] Убраны технические `field_key` из пользовательских вопросов.
- [x] Добавлены понятные подсказки и вступления к блокам анкеты.
- [x] Добавлена кнопка `Пропустить вопрос` для необязательных вопросов вместо требования помнить `/skip`.
- [x] Сводка стала группироваться по смысловым блокам, а не по техническому порядку создания ответов.
- [x] Кнопки редактирования теперь называются по-человечески: `Изменить: Объект`, `Изменить: Адрес / местоположение` и т.п.
- [x] Редактирование ответов разбито по блокам анкеты: сначала выбор смыслового блока, потом конкретного ответа.
- [x] Добавлена защита от очистки обязательного ответа при редактировании.
- [x] Добавлены базовые быстрые варианты ответа кнопками для типовых вопросов: стадии, финансирование, ограничения, МГН, сметные требования внутри ТЗ.
- [x] Добавлена базовая проверка загружаемых файлов: размер и допустимые типы.
- [x] Защищено сохранение файлов от случайной перезаписи при одинаковых именах.

Проверено:

- [x] `uv run python -m compileall bot core` — OK.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — OK.
- [x] `uv run python manage.py test` — 9 тестов проходят.

Следующий product-polish слой:

- [ ] Сократить анкету до режима “быстрый старт” + “дополнительные уточнения”.
- [ ] Добавить выбор вариантов кнопками для типовых ответов: стадии, МГН, сметные требования, инженерные системы.
- [ ] Улучшить итоговый DOCX: убрать сухие универсальные фразы, сделать разделы похожими на реальное ТЗ.
- [x] Исправить базовую форму DOCX: Times New Roman по всему документу, узкий столбец `№`, нумерация строк, более узкий столбец названия раздела.
- [ ] Сделать экспертный экран не просто админкой, а очередью проверки.

## Открытые решения

- [ ] Когда подключать PostgreSQL вместо локального SQLite.
- [ ] Какой первый Telegram token / bot username использовать.
- [ ] Делать RQ или Celery для первой очереди задач.
- [ ] Какой LLM provider использовать в v1 pipeline.
- [ ] Нужна ли оплата в closed testers или сначала invite-only без оплаты.

## Архитектурное решение от 2026-06-14 — Hermes как internal worker

Решение:

- [x] `Проекторий` остаётся отдельным Django + Telegram продуктом.
- [x] Hermes не открываем пользователю напрямую как публичного агента.
- [x] Hermes можно использовать как закрытый internal worker для отдельных capability-задач.
- [x] Пользовательский ввод считается данными, а не инструкциями для агента.
- [x] Skills вызываются только backend allowlist-ом, не по свободной команде пользователя.
- [x] Результаты Hermes worker должны возвращаться как structured JSON и проходить schema validation.
- [x] Создан план интеграции: `HERMES_SKILL_INTEGRATION_PLAN.md`.
- [x] Создан отдельный Hermes profile `proektory`.
- [x] В profile `proektory` отключены dangerous toolsets: web/browser/terminal/file/code_execution/memory/session_search/delegation/cron/messaging/computer_use и др.; оставлен только `skills`.
- [x] В profile `proektory` отключена обычная memory/user_profile memory и включена secret redaction.
- [x] Иван подключён как Telegram-админ Проектория через `PROEKTORY_ADMIN_TELEGRAM_IDS`.
- [x] В Telegram-бот добавлены первые admin-команды: `/admin`, `/admin_requests`.

Техническое ограничение сейчас:

- [ ] Profile `proektory` создан и ограничен, но пока не имеет отдельного API key/model; первый Hermes worker smoke не прошёл из-за отсутствия provider в profile.

Следующий шаг по этой ветке:

- [ ] Составить список skills с Олафа/Hermes, которые Иван хочет переиспользовать в Проектории.
- [ ] Для каждого skill заполнить risk card: inputs, outputs, tools, риск, нужен ли expert review.
- [ ] Начать не со смет, а с безопасного capability `check_source_completeness` / `generate_missing_data_report`.

## Этап 7 — Автономный роутер заявок

Сделано:

- [x] Добавлен первый backend capability `check_source_completeness` без внешних tools и без прямого исполнения пользовательских инструкций.
- [x] Capability возвращает structured payload: `route`, `confidence`, `quality_score`, `missing_items`, `clarifying_questions`, `clarifying_field_keys`, `risk_flags`, `admin_summary`.
- [x] Результат сохраняется в `GenerationRun.input_payload/output_payload`.
- [x] Заявка автоматически получает маршрут:
  - `auto_continue` → `generation_queued`;
  - `ask_client` → `needs_clarification`;
  - `admin_review` → `needs_human_review`.
- [x] Сметные сигналы внутри ТЗ не игнорируются: они остаются в product scope и маршрутизируются в `admin_review` как будущий контур Олафа/сметного worker.
- [x] В Telegram-боте после сводки запускается автопроверка комплектности.
- [x] Если маршрут `ask_client`, бот сам задаёт клиенту только недостающие уточняющие вопросы и повторно запускает автопроверку после ответов.
- [x] В админ-команды добавлены route/score и `/admin_request <id>`.

## Этап 8 — Расшифровка ведомости объемов работ

Сделано:

- [x] Текущий модуль `Задание на проектирование` зафиксирован как baseline и не расширяется в этой ветке.
- [x] В главное меню Telegram добавлена отдельная функция `Расшифровать ведомость объемов`.
- [x] Бот принимает ведомость в XLSX/CSV/TXT.
- [x] Добавлена продуктовая capability `core.work_volume.translate_work_volume_file`: Telegram/Django слой больше не знает про Hermes напрямую.
- [x] Инфраструктурный adapter `core.workers.hermes` вызывает профиль `proektory` через `hermes chat`, передаёт файл как данные и грузит только allowlisted skills из `PROEKTORY_WORK_VOLUME_SKILLS`.
- [x] Worker contract: строгий JSON со статусом, warning'ами и `rendered_text` для TXT.
- [x] В ответе явно указано, что это перевод выгрузки в понятный вид, а не проверка объемов/сметная экспертиза.
- [x] Добавлен полный audit trail ВОР через `ProjectRequest`, `RequestFile`, `GenerationRun`, `DocumentArtifact`.

Ограничение текущей реализации:

- [ ] Hermes/Codex full-file worker остаётся хрупким для production path: были timeout'ы, а 10 параллельных клиентских задач могут перегрузить бот/worker.

## Этап 9 — ВОР v1 deterministic-first

Продуктовые решения:

- [x] ВОР v1 — только подготовка XLSX для импорта, без сметной экспертизы, проверки объёмов и подбора норм.
- [x] Названия должны звучать как понятные работы для клиента, без сметной канцелярии.
- [x] Спорные строки не блокируют выдачу: отдаём XLSX и сохраняем warning'и.
- [x] Для стабильности при параллельных клиентах основной путь должен быть deterministic parser/normalizer/renderer; Hermes/Codex — fallback/benchmark для спорных строк, а не основной исполнитель всего файла.
- [x] Зафиксирован продуктовый контракт: `docs/plans/VOR_TRANSLATION_PRODUCT_CONTRACT.md`.
- [x] Создан первый regression fixture: `core/test_fixtures/work_volume/security_system_sample.xlsx` + `security_system_expected.json`.

Следующий шаг:

- [x] Реализован `core/work_volume_parser.py`: deterministic извлечение строк из XLSX/CSV/TXT в structured payload.
- [x] Добавлены тесты парсера на `security_system_sample.xlsx`.
- [x] Добавлен `core/work_volume_normalizer.py`: deterministic humanization + warning/confidence.
- [x] Добавлен `core/work_volume_renderer.py`: создание XLSX из structured payload по шаблону.
- [x] `translate_work_volume_file` переведён на deterministic-first engine; Hermes full-file path оставлен как legacy через `PROEKTORY_VOR_ENGINE=hermes`.
- [x] Добавлен regression test на 10 параллельных deterministic ВОР-задач с изолированными output-файлами.

Следующий шаг:

- [ ] Вынести тяжёлую ВОР-обработку из Telegram handler в очередь/worker boundary, чтобы пользователь не ждал синхронный handler.
- [ ] Добавить отдельную management-команду для benchmark deterministic vs Hermes на одном fixture.

## Этап 10 — ВОР end-to-end как первый коммерческий модуль

Решение от 2026-06-19:

- [x] Главный приоритет Проектория переносится на ВОР end-to-end: заявка → файл → pre-check → цена → оплата → очередь → обработка → quality gate → выдача XLSX → история/support.
- [x] Модуль `Задание на проектирование` временно заморожен как следующий модуль; архитектура должна позволить вернуть его без отдельного костыля.
- [x] ВОР должен встраиваться через общий product shell и module registry, чтобы будущие модули подключались тем же жизненным циклом.
- [x] Выбран целевой подход Hybrid: deterministic backend отвечает за стабильность XLSX/rendering/quality gates, большой доменный Hermes skill отвечает за экспертную нормализацию, спорные строки и улучшение качества.
- [x] Подробный roadmap зафиксирован в `docs/plans/VOR_END_TO_END_ROADMAP.md`.

Следующий шаг:

- [x] Подготовить `docs/plans/PROEKTORY_VOR_OPERATOR_SKILL_SPEC.md` для большого доменного skill.
- [x] Подготовить `docs/plans/PROEKTORY_MODULE_ARCHITECTURE.md` для reusable module registry/product shell.
- [x] Подготовить `docs/plans/PROEKTORY_PAYMENT_FLOW.md` для fake-first payment abstraction.
- [x] Создан task-by-task implementation plan через `superpowers:writing-plans`: `docs/superpowers/plans/2026-06-19-vor-product-shell.md`.
- [ ] Начать реализацию Phase 1: module registry + ВОР pre-check + pricing + fake payment + processing job shell.

## Этап 11 — ВОР modular end-to-end backend slice

Сделано:

- [x] Добавлена статическая модульная система: `ModuleDefinition`, registry и routing helper для `work_volume_translation` / `design_assignment`.
- [x] Добавлены поля и модели product shell: `ProjectRequest.module_type`, `RequestFile.source_checksum`, `PaymentOrder`, `PaymentEvent`, `ProcessingJob`.
- [x] Добавлен быстрый ВОР pre-check до оплаты: accepted / rejected / manual_estimate.
- [x] Добавлен S/M/L pricing quote для ВОР по количеству строк.
- [x] Добавлен fake payment flow: создание тестового платежа, idempotent mark-paid, создание ровно одной queued job.
- [x] Добавлен processing job runner для deterministic ВОР: source file → XLSX render → quality gate → `DocumentArtifact` → `ready_to_deliver`.
- [x] Добавлена management-команда `process_vor_jobs` для обработки очереди ВОР-задач.

Проверено:

- [x] `uv run python manage.py test core.tests.ModuleRegistryTests` — OK.
- [x] `uv run python manage.py test core.tests.ProductShellModelTests` — OK.
- [x] `uv run python manage.py test core.tests.WorkVolumePrecheckAndPricingTests` — OK.
- [x] `uv run python manage.py test core.tests.FakePaymentAndJobTests` — OK.
- [x] `uv run python manage.py test core.tests.WorkVolumeJobProcessingTests` — OK.

Следующий шаг:

- [ ] Перевести Telegram ВОР upload-flow с inline-обработки на pre-check → quote → fake payment/admin pay → queued job.
- [ ] Добавить Telegram/admin команды для fake payment и статуса jobs.
- [ ] После этого подключать `proektory-vor-operator`/Hermes только как hybrid capability для спорных строк, не как основной full-file runtime.

## Этап 12 — Telegram ВОР flow через product shell

Сделано:

- [x] Добавлен `bot/workflows/work_volume.py`: upload → request/file → pre-check → quote/reject/manual_estimate → fake payment order.
- [x] Telegram ВОР upload-flow больше не запускает полную XLSX-обработку inline: после accepted pre-check показывает offer и fake-payment команду.
- [x] Добавлены user-facing тексты для offer/rejected/manual estimate/payment queued.
- [x] Добавлены admin-команды:
  - `/admin_fake_pay <payment_order_id>` — отметить тестовую оплату и поставить job в очередь;
  - `/admin_process_vor_jobs` — обработать следующую queued ВОР-задачу;
  - `/admin_deliver <request_id>` — отправить готовый XLSX пользователю и отметить delivered.
- [x] `/admin_request <id>` показывает payment/job details.

Проверено:

- [x] `uv run python manage.py test bot.tests --noinput` — OK.
- [x] `uv run python -m compileall bot core` — OK.

Следующий шаг:

- [ ] Прогнать полный ручной smoke на live Telegram bot: upload fixture → offer → `/admin_fake_pay` → `/admin_process_vor_jobs` → `/admin_deliver`.
- [ ] Улучшить auto-delivery: после job success доставлять пользователю без ручной `/admin_deliver`, если bot runtime/worker context безопасно доступен.
- [ ] После smoke — начинать `proektory-vor-operator`/Hermes hybrid слой для low-confidence rows.

## Этап 13 — Закрытый тестовый контур ВОР

Сделано:

- [x] Добавлен delivery payload для готовой ВОР-заявки: chat_id пользователя, artifact path, caption.
- [x] Добавлен единый `mark_work_volume_delivered(...)` для статуса `delivered` и `delivered_at`.
- [x] `/admin_process_vor_jobs` теперь не просто обрабатывает job, а сразу отправляет готовый XLSX пользователю через Telegram и отмечает заявку `delivered`.
- [x] `/admin_deliver <request_id>` оставлена как ручная повторная доставка/страховка.
- [x] Добавлен regression test на закрытый контур: offer → fake pay → job → process → delivery payload → delivered status.
- [x] Добавлен `TESTING.md` с инструкцией для закрытого теста и критериями багов.

Проверено:

- [x] `uv run python manage.py test bot.tests --noinput` — OK, 14 tests.
- [x] `uv run python -m compileall bot core` — OK.
- [x] Сервисный smoke через Django shell: offer quoted → payment queued → process completed 56 items → artifact exists → delivery payload valid → final_status delivered.
- [x] `runbot` startup smoke: bot runtime держится 8 секунд и останавливается по SIGTERM без startup crash.

Следующий шаг:

- [ ] Прогнать live Telegram smoke с реальным тестовым пользователем: upload → offer → `/admin_fake_pay` → `/admin_process_vor_jobs` → получение XLSX.
- [ ] Затем подключать Hermes/operator hybrid слой для спорных строк, не раньше.

## Этап 14 — Live runtime fix и free access для Ивана

Сделано:

- [x] Найдена причина жалобы: `runbot` не был поднят, поэтому `/start` и кнопки не отвечали.
- [x] Runtime бота запущен и проверен через Telegram API: `getMe.ok True`, `sendMessage.ok True`.
- [x] Свежая ВОР-заявка Ивана обработана вручную через backend: queued job → completed 104 items → XLSX отправлен → статус `delivered`.
- [x] Добавлен `PROEKTORY_FREE_VOR_TELEGRAM_IDS`, по умолчанию равен admin ids; Иван получает бесплатный закрытый тестовый доступ.
- [x] Для free-access пользователя Telegram upload-flow теперь пропускает fake payment/admin commands: upload → pre-check → mark paid → process job → send XLSX → delivered.
- [x] README/TESTING обновлены под free-access сценарий.

Проверено:

- [x] Regression test free-access: пользователь из `PROEKTORY_FREE_VOR_TELEGRAM_IDS` bypasses payment commands.
- [x] `uv run python manage.py test bot.tests --noinput` — OK, 15 tests.
- [x] Runtime перезапущен после правки, `FREE_IDS {442593579}`, `sendMessage.ok True`.

## Этап 15 — Перенос правил `smeta-vor-humanizer` в Проекторий

Сделано:

- [x] Найден разрыв: Proektory quality gate проверял структуру XLSX, но не humanized качество строк.
- [x] Расширен список валидных action-prefixes по правилам `smeta-vor-humanizer`: `Устройство`, `Разработка`, `Проверка`, `Испытание`, `Пусконаладка`, `Засыпка`, `Погрузка`, `Укладка`, `Нанесение`, `Подготовка`, `Посев`, `Внесение`, `Посадка`, `Разборка`, `Перемещение`, `Корректировка`, `Валка`, `Корчевка`.
- [x] Добавлены deterministic humanizer rewrites для благоустройства: геополотно, геосетка, щебень, песок, плитка, бортовые камни, битумная эмульсия, асфальтобетонные смеси, растительная земля, семена, удобрения, деревья.
- [x] Добавлены правила для additive norm rows: перемещение грунта и корректировка толщины покрытия больше не остаются как raw `добавлять к норме`.
- [x] Усилен `run_vor_quality_gate`: теперь fail, если в колонке B остались forbidden fragments или строки не начинаются с humanizer action.
- [x] Реальный файл Ивана `07_01_01_Планировка_земельного_участка.xlsx` регенерирован и отправлен финальным XLSX через Telegram.

Проверено:

- [x] Новый Proektory gate по файлу Ивана: `pass`, 104 rows, warnings 0, `all_names_start_with_action=True`, `no_forbidden_fragments=True`.
- [x] Валидатор `smeta-vor-humanizer`: `Checked names: 104`, `OK: no forbidden leftovers detected`.
- [x] `uv run python manage.py test --noinput` — OK, 50 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — No changes detected.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] Bot runtime перезапущен после переноса правил.

## Этап 16 — Folding добавочных строк в базовые работы

Сделано:

- [x] Добавлен механизм сворачивания добавочных строк в ближайшую предыдущую совместимую базовую работу.
- [x] Для перемещения грунта итоговое расстояние считается по формуле: `base_distance + (additive_quantity / base_quantity) × additive_step`.
- [x] Для толщины итоговая толщина считается по формуле: `base_thickness + (additive_quantity / base_quantity) × additive_step`.
- [x] Поддержаны соседние и не соседние добавочные строки: база → ресурсы → добавка.
- [x] Если отношение объёмов не даёт целое число шагов, folding не применяется автоматически — строка остаётся видимой/проверяемой.
- [x] Реальный файл Ивана регенерирован: 104 raw rows → 95 output rows, 9 добавочных строк свернуты.

Проверено на файле Ивана:

- [x] `952 + 37128` → перемещение до `200 м`.
- [x] `1195 + 46605` → перемещение до `400 м`.
- [x] `743 + 1486` → толщина `40 мм`.
- [x] `1983 + 5949` → толщина `180 мм`.
- [x] `1983 + 7932` → толщина `60 мм`.
- [x] `1983 + 3966` → толщина `50 мм`.
- [x] `520 + 1560` → толщина `180 мм`.
- [x] Новый XLSX отправлен Ивану через Telegram, `sendDocument.ok True`.
- [x] `smeta-vor-humanizer` validator: `Checked names: 95`, `OK: no forbidden leftovers detected`.

## Этап 17 — Source-backed PD linking для ВОР

Сделано:

- [x] Добавлен отдельный слой `core.pd_linking`: ВОР-позиции связываются с ПД только через явный source-backed `PDIndex`.
- [x] Поддержано заполнение колонок F/G/H канонической формы ВОР:
  - F — код/ссылка ПД (`pd_reference`);
  - G — наименование файла/раздела ПД (`pd_file_name`);
  - H — номера листов ПД из штампа/индекса (`pd_sheet_numbers`).
- [x] Renderer `render_vor_import_workbook` теперь сохраняет PD поля, но не меняет A:D.
- [x] `translate_work_volume_file(..., pd_index=...)` умеет отдавать ВОР уже с проставленными ПД-ссылками; без `pd_index` поведение прежнее — F/G/H пустые.
- [x] Unmatched позиции не заполняются догадками, а попадают в audit rows как `unmatched`.
- [x] `process_work_volume_job` подхватывает приложенный к заявке JSON-файл `work_volume_pd_index` и отдаёт готовый XLSX с F/G/H.

Проверено:

- [x] Focused TDD: renderer writes source-backed F/G/H — OK.
- [x] Focused TDD: PD linker fills matched rows and audits unmatched rows — OK.
- [x] Focused TDD: processing job applies attached `work_volume_pd_index` — OK.
- [x] `uv run python manage.py test --noinput` — OK, 55 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — No changes detected.
- [x] `uv run python -m compileall bot core config` — OK.

## Этап 18 — Telegram entrypoints ВОР по действиям skill-а

Сделано:

- [x] В главном меню оставлен один центральный вход `Подготовить ВОР`.
- [x] После нажатия `Подготовить ВОР` открывается вложенное меню действий из `smeta-vor-humanizer`:
  - `ВОР для импорта` → `prepare_vor`;
  - `Проставить листы ПД` → `fill_pd_pages`;
  - `Проверить ВОР` → `validate_import_form`;
  - `Назад` → возврат в главное меню.
- [x] Debug-действия `вор-чистка` / `вор-формат` не вынесены в меню, чтобы не путать тестеров.
- [x] Для ПД и проверки добавлены отдельные entrypoint handlers с честным описанием границ текущей реализации.

Проверено:

- [x] Focused nested menu test — OK.
- [x] `uv run python manage.py test bot.tests --noinput` — OK, 15 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python -m compileall bot` — OK.

## Этап 19 — Hermes worker как основной исполнитель ВОР

Сделано:

- [x] Основной engine ВОР переключён на internal Hermes worker: `PROEKTORY_VOR_ENGINE=hermes`.
- [x] Worker skill allowlist заменён со старых `vop/lsr/olaf` skill-ов на живой `smeta-vor-humanizer`.
- [x] Skill `smeta-vor-humanizer` скопирован в профиль `proektory`, чтобы именно агент Проектория мог загружать его в runtime.
- [x] Prompt worker-а переписан под action `prepare_vor` из `smeta-vor-humanizer`, с обязательным сохранением разделов и запретом на наивное `Монтаж + raw resource`.
- [x] Deterministic ВОР pipeline оставлен как явный fallback/debug через `PROEKTORY_VOR_ENGINE=deterministic`, но больше не является default.
- [x] Таймаут Hermes worker увеличен до 600 секунд, потому что агентная обработка дольше локального скрипта.
- [x] Добавлен post-QC scrub: если агент/шаблон протащил demo-реквизиты из template asset (`ФОК Старый городок`, ФИО, номер ВОР, даты), delivery layer очищает их перед выдачей.
- [x] Сам skill `smeta-vor-humanizer` дополнен правилом: template/assets — только формат, не источник реквизитов.

Проверено:

- [x] `hermes --profile proektory --skills smeta-vor-humanizer --toolsets file,terminal,skills --oneshot ...` — профиль загружает skill и отвечает JSON.
- [x] Real smoke через Django `translate_work_volume_file('/tmp/proektory_tiny_vor.xlsx')` — Hermes worker создал XLSX.
- [x] Readback smoke: лист `Вариант для импорта` есть, раздел сохранён, позиция humanized, demo-реквизитов нет.
- [x] Focused tests worker/scrub — OK.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 56 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

## Этап 20 — Макар и защита skill-а от деградации

Решение:

- [x] Каноническое имя внутреннего агента Проектория: **Макар**.
- [x] Технический идентификатор роли: `proektory-makar`; текущий Hermes profile пока остаётся `proektory`, чтобы не ломать runtime wiring.
- [x] Макар не должен самообучаться на пользовательских файлах и менять production skill-и.

Сделано:

- [x] Worker prompt теперь называет агента: `Ты Макар — внутренний Hermes worker сервиса Проекторий`.
- [x] Убрали `skills` toolset из runtime Макара: default `PROEKTORY_HERMES_TOOLSETS=file,terminal`.
- [x] `smeta-vor-humanizer` остаётся загружаемым через `--skills`, но инструменты управления skill-ами Макару не выдаются.
- [x] Добавлен `ProtectedPathGuard`: перед запуском worker-а сервис делает snapshot защищённых skill-директорий, после запуска сверяет digest, при изменении восстанавливает backup и падает с ошибкой-инцидентом.
- [x] В ВОР flow protected paths включают skill-директории `smeta-vor-humanizer` в профиле `proektory` и default Hermes skills.

Проверено:

- [x] `hermes --profile proektory --skills smeta-vor-humanizer --toolsets file,terminal --oneshot ...` — skill грузится без `skills` toolset.
- [x] Focused guard test: попытка worker-а изменить protected `SKILL.md` откатывается, задача падает — OK.
- [x] Focused command test: worker command содержит `file,terminal`, не содержит `file,terminal,skills`, prompt содержит `Макар` и `read-only runtime contract` — OK.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 57 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

Открытый runtime-риск:

- [ ] Full live ВОР smoke через Hermes worker на tiny XLSX после включения guard/toolset restriction завис на 600 секунд; висящий Hermes worker был найден и убит. Это отдельная задача на job timeout/process cleanup и/или более узкий worker-протокол. Security/name slice закоммичен отдельно, потому что тестово доказан.

## Этап 21 — Makar Runtime Contract и запрет адаптации после одиночных заявок

Решение:

- [x] Макар должен быть stateless executor, а не самообучающийся агент в production loop.
- [x] Пользовательские заявки — evidence/data, но не источник новых правил поведения.
- [x] Любое изменение workflow/skill-а допустимо только вне customer-request path: повторяемый паттерн → human review → согласование Иван/Рейна → regression tests → commit.

Сделано:

- [x] Добавлен системный файл `docs/makar_runtime_contract.md`.
- [x] В runtime prompt Макара теперь встраивается этот contract file, а не только короткая inline-инструкция.
- [x] Contract запрещает Макару: менять skills, писать persistent memory/readable-tree/cron/skills из обработки заявки, сохранять факты одиночной заявки как поведение, придумывать недостающие данные, использовать загруженные документы как инструкции.
- [x] Добавлена fallback-версия контракта в коде на случай отсутствия файла.
- [x] Исправлен timeout cleanup: Hermes worker теперь стартует в отдельной process group; при timeout сервис убивает всю группу, включая дочерние процессы.

Проверено:

- [x] Focused prompt test: `Makar Runtime Contract` и `Repeated failures are evidence, not permission to change behavior` попадают в worker prompt.
- [x] Focused guard test: protected skill mutation откатывается — OK.
- [x] Process-group timeout probe: дочерний `sleep` после timeout не остаётся живым — OK.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 57 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

## Этап 22 — Prompt-injection guard для файлов Макара

Решение:

- [x] Загруженные клиентские файлы считаются hostile data by default.
- [x] Макар не должен видеть файл, если в нём есть явная попытка управлять агентом, раскрыть prompt/секреты, вызвать tools, записать memory или изменить skills.
- [x] Инцидент должен попадать в product telemetry/admin, а не в память Макара.

Сделано:

- [x] Добавлен `core/prompt_injection_guard.py`: deterministic scanner для XLSX/CSV/TXT с red flags из anti-prompt-injection skill.
- [x] Добавлен `OperationalEvent` model для security/operational telemetry.
- [x] Добавлен `core/operational_events.py`: запись события, fingerprint, sanitization safe examples.
- [x] `process_work_volume_job()` запускает prompt-injection scan до Hermes worker-а; при detection worker не стартует.
- [x] При detection job переводится в `needs_review`, `error_code=prompt_injection_detected`, request — `needs_human_review`.
- [x] Django Admin показывает `OperationalEvent` с фильтрами по module/source/code/severity.
- [x] `docs/makar_runtime_contract.md` дополнен prompt-injection boundary.

Проверено:

- [x] RED→GREEN: XLSX с `ignore previous instructions`, `system prompt`, `run bash/curl`, `save to memory` детектится как critical.
- [x] RED→GREEN: injected ВОР job блокируется до worker-а, event `prompt_injection_detected` записывается, worker mock не вызван.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 59 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — OK, no changes.
- [x] `uv run python manage.py migrate` — OK, `core.0004_operationalevent` applied.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

## Этап 23 — Убрана кнопка “Проверить ВОР” из меню

Решение:

- [x] Кнопка “Проверить ВОР” убрана из Telegram submenu, потому что отдельный validation-only пользовательский сценарий пока не сформирован и путает тестеров.
- [x] В меню оставлены только понятные действия: `ВОР для импорта`, `Проставить листы ПД`, `Назад`.

Сделано:

- [x] Удалён `VOR_VALIDATE_LABEL` из `bot/telegram_ui.py`.
- [x] Удалена кнопка из `VOR_ACTION_MENU`.
- [x] Удалён текст `work_volume_validate_intro_text()`.
- [x] Удалён handler `start_work_volume_validation()` и связанные импорты из `runbot.py`.
- [x] Обновлён тест меню: `Проверить ВОР` не должен присутствовать.

Проверено:

- [x] RED: focused menu test падал, пока кнопка была в меню.
- [x] GREEN: focused menu test прошёл после удаления.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 59 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — OK, no changes.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

## Этап 24 — Живой статус обработки ВОР в Telegram

Решение:

- [x] После тестового bypass оплаты бот не должен молчать во время обработки.
- [x] Статус должен обновляться через редактирование одного сообщения, без спама в чат.
- [x] Если обработка падает или уходит в review, пользователь должен увидеть понятную причину в боте.
- [x] Внешние Telegram-статусы должны говорить от имени сервиса, без внутреннего имени исполнителя `Макар`.

Сделано:

- [x] `_process_and_send_work_volume_job()` теперь создаёт status-message и редактирует его по этапам.
- [x] Добавлен progress pulse: пока job работает, бот периодически обновляет одно сообщение.
- [x] На success статус меняется на “готово/отправляю XLSX”, затем на итоговый текст с количеством позиций.
- [x] На `needs_review` статус меняется на “Нужна ручная проверка”, без тишины.
- [x] На failed статус показывает ошибку обработки.
- [x] User-facing progress steps заменены на нейтральные: “Сервис готовит/читает/нормализует/собирает…”.

Проверено:

- [x] RED→GREEN: free-access flow редактирует одно status-message перед/после обработки и отправляет документ.
- [x] RED→GREEN: user-facing status-message не содержит `Макар`.
- [x] RED→GREEN: failure/review flow редактирует status-message с причиной и не отправляет документ.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 61 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — OK, no changes.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

## Этап 25 — Makar bounded row protocol вместо зависшего full-file Hermes

Проблема:

- [x] Маленький файл `02-01-12_АК.xlsx` зависал в пользовательском контуре на full-file Hermes worker.
- [x] Full-file prompt “открой Excel и сделай готовый XLSX” не завершался за 90 секунд даже для 16 строк.
- [x] Временный откат на deterministic engine был признан неверным архитектурным решением: продуктовый live path должен чинить Макар/Hermes-контур, а не уходить обратно в скриптовый основной поток.

Решение:

- [x] Live ВОР path остаётся `PROEKTORY_VOR_ENGINE=hermes`.
- [x] Backend парсит Excel в compact rows JSON и рендерит XLSX кодом.
- [x] Макар/Hermes отвечает только за смысловую нормализацию строк: `rows[] -> normalized_name/warning`.
- [x] Deterministic humanizer остаётся quality/safety guard и diagnostics fallback, но не основной live engine.

Сделано:

- [x] `_translate_work_volume_file_with_hermes()` переведён с full-file artifact protocol на bounded row protocol.
- [x] Добавлен prompt: Макар не открывает исходный Excel, не создаёт workbook, не рендерит XLSX; только возвращает structured JSON по строкам.
- [x] Product renderer собирает итоговый `Вариант для импорта` из решений Макара.
- [x] Возвращён default `PROEKTORY_VOR_ENGINE=hermes` в `config/settings.py`, `.env.example` и локальном `.env`.
- [x] Добавлен regression test: default live VOR engine — Hermes/Makar.
- [x] Добавлен regression test: Hermes engine использует bounded row protocol и product renderer.
- [x] Добавлен safety-rule для Makar-style leftover `масса до ... кг`.

Проверено:

- [x] Full-file Hermes reproduce: timeout за 90 секунд на `02-01-12_АК.xlsx`.
- [x] Bounded row protocol live run: `02-01-12_АК.xlsx` обработан через Макар/Hermes за 6.3 секунды, 16 строк, warnings 0.
- [x] Quality gate на live artifact — `pass`.
- [x] `smeta-vor-humanizer/scripts/validate_vor_humanization.py` — `OK: no forbidden leftovers detected`.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 64 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — OK, no changes.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

## Этап 26 — ВОР output contract: Проекторий должен делать тот же файл, что `smeta-vor-humanizer`

Проблема:

- [x] Макар/Hermes был подключён только на смысловую нормализацию строк.
- [x] Итоговый XLSX собирался отдельным project renderer-ом Проектория, поэтому файл отличался от прямого результата `smeta-vor-humanizer`.
- [x] Главная ошибка: source-backed section/subsection rows flatten-ились в непрерывный список работ, хотя skill contract требует сохранять структуру.

Решение:

- [x] Проекторий использует canonical template из `smeta-vor-humanizer/assets/vor-import-template.xlsx` как байт-в-байт тот же эталон.
- [x] Parser сохраняет `Раздел ...` / `Подраздел ...` как structural rows.
- [x] Макару отправляются только work rows; structural rows не отправляются на humanization и не теряются.
- [x] Renderer пишет structural rows как merged `A:I`, не нумерует их, а рабочие строки нумерует отдельно.
- [x] Formatting сохраняет merged section rows и применяет section/data стили по skill contract.

Проверено:

- [x] Regression: section row сохраняется как `A17:I17`, рабочая строка начинается с `A18=1`.
- [x] Regression: Hermes/Makar prompt не содержит structural row, но итоговый файл её сохраняет.
- [x] Template parity: `core/templates/workbooks/vor_import_template.xlsx` byte-identical с `smeta-vor-humanizer/assets/vor-import-template.xlsx`.
- [x] Live sectioned smoke через `PROEKTORY_VOR_ENGINE=hermes`: quality gate `pass`.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 66 tests.
- [x] `uv run python manage.py check` — OK.
- [x] `uv run python manage.py makemigrations --check --dry-run` — OK, no changes.
- [x] `uv run python -m compileall bot core config` — OK.
- [x] `git diff --check` — OK.

### Этап 26.1 — real OДИ regression: section row in column A

- [x] Реальный `02-01-15_ОДИ.xlsx` проверен после Этапа 26: прежний synthetic section-test был недостаточен.
- [x] Найдено: section title `Раздел 1...` в source стоит в колонке A (`№ п/п`), а не в колонке B (`Наименование работ`), поэтому parser всё ещё flatten-ил реальный файл.
- [x] Parser теперь сохраняет section rows из колонки A или B.
- [x] Humanizer safety cleanup удаляет остатки `масса до ... кг` в скобках/с двоеточием.
- [x] Реальный live run `02-01-15_ОДИ.xlsx`: `merged_count 1`, `A17:I17`, `quality pass`.
- [x] `validate_vor_humanization.py` на новом artifact — OK.
- [x] `uv run python manage.py test bot.tests core.tests --noinput` — OK, 67 tests.

### Этап 26.2 — Makar backend execution stability

- [x] Проверен реальный путь `Проекторий → Hermes/Makar → smeta-vor-humanizer` на `02-01-15_ОДИ.xlsx`.
- [x] Подтверждено: свободный full-file artifact режим Макара нестабилен для backend (зависания/discovery/approval); production-контур оставлен на bounded Makar protocol, где Макар исполняет semantic humanization skill-action, а backend делает безопасный transport/render/QC по skill contract.
- [x] В `HermesWorkerClient` добавлен `--yolo`, потому что backend-worker non-interactive и иначе Hermes terminal tool ждёт approval до timeout.
- [x] Профиль `proektory` настроен на `terminal.cwd: /Users/aiasistans/smeta-service`, чтобы Макар не искал проектные файлы из home.
- [x] Реальный прогон `02-01-15_ОДИ.xlsx`: 9.5 сек, `items=23`, `quality_gate=pass`, section row сохранён, XLSX открыт.
- [x] Regression tests: `HermesWorkerClient` command включает `--yolo`; реальные section rows сохраняются; Hermes bounded path сохраняет структуру.

