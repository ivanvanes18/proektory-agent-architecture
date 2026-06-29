# Decision Log

## 2026-06-14 — Hermes as internal worker

Decision: Проекторий remains Django + Telegram product backend. Hermes is used as a closed internal worker for allowed capabilities, not as public user interface.

Reasons:

- product backend controls users, files, payments, statuses, audit, rendering, delivery;
- skills are selected by backend allowlist;
- user input is untrusted data;
- outputs must be structured JSON and validated.

## 2026-06-19 — Modular product shell

Decision: Проекторий becomes modular service system, not a pile of buttons.

Canonical product flow:

```text
module selection → intake → pre-check → offer/payment → processing job → artifact → delivery/admin
```

First commercial module: VOR translation/import preparation.

## 2026-06-29 — Agent executor research verdict

Decision/hypothesis after research: direct public Makar Telegram bot is not recommended as the main product path. It can be useful as an internal operator console.

Recommended shape:

```text
Client → Proektory bot/site → Django jobs
                                ↓
                     Makar internal worker/operator
                                ↓
                       skill execution + artifact
                                ↓
                       QC → delivery client
```

## Open decision

Whether to move from bounded row protocol to executable skill action runner as the canonical VOR runtime.

Current recommendation: staged migration.
