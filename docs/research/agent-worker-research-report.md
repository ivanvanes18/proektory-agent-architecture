# Research Report — How to connect Proektory to an AI executor like a human operator

Дата: 2026-06-29

## Research question

Как подключить Telegram/Django service к AI agent executor так, чтобы агент выполнял функции человеческого исполнителя заявки: брал задачу, работал по регламенту/skill, возвращал artifact, а сервис отдавал результат клиенту?

## Executive verdict

Модель “service + internal agent executor” правильная. Неправильно подключать агента как свободный публичный чат. Правильный слой — job/action/artifact contract.

```text
Bot/Site → Backend → Job → Action Contract → Internal Agent Worker → Artifact → QC → Delivery
```

## Findings from Hermes docs

### Profiles

Hermes profiles isolate config, `.env`, `SOUL.md`, memory, sessions, skills, cron/jobs and state DB per profile. This fits Makar as a separate role/profile.

Caveat: profile is not a filesystem sandbox. With local terminal backend, the agent still has OS-user access. Need tool restrictions, cwd, sandbox/VM/Docker or separate OS user for production.

### Skills

Skills are procedural knowledge/regulations. They can be preloaded, but a skill is not automatically a stable backend function. Product execution needs a named action and output schema.

### One-shot CLI

Good MVP worker interface:

```bash
hermes --profile proektory --skills smeta-vor-humanizer --oneshot "..."
```

Pros: simple, process-level isolation, timeout possible.
Cons: startup overhead, progress is hard, JSON parsing must be strict.

### API Runs

Hermes API supports runs/events/stop/approval. Good future integration surface for progress and admin UI. File upload limitation means product backend should store files and pass paths/metadata, not raw upload via API.

### Kanban/Cron

Useful for internal routines or multi-agent operations, not recommended as the source of truth for user requests/payments/SLA. Django DB should own product state.

## General architecture patterns

- Use job queue/workflow engine for task lifecycle.
- Use action contracts and artifact contracts.
- Treat LLM/agent as untrusted semi-autonomous executor.
- Add prompt-injection defenses and least-privilege tools.
- Make human review a first-class state.
- Add observability: job id, run id, stage timings, tool calls, artifact hash, QC result.

## Options evaluated

### Option A — Direct public Makar bot

```text
Client → Hermes/Makar Telegram bot → skill → result
```

Verdict: not recommended for main product.

Risks:

- weak product lifecycle;
- prompt injection;
- payment/status/audit complexity;
- tool/memory/skill exposure;
- unstable artifact contract;
- hard QC and review gates.

### Option B — Proektory backend + Makar internal worker

```text
Client → Proektory bot/site → Django job → Makar worker → artifact → QC → delivery
```

Verdict: recommended main architecture.

### Option C — Hybrid with internal Makar operator bot

```text
Client → Proektory bot/site → Django queue
                                ↓
                     Makar internal Telegram operator console
```

Verdict: recommended as operator/admin interface, not public client interface.

## Key implementation implication

Do not rely on:

```text
"Макар, вот файл, сделай по skill"
```

Use:

```text
action: work_volume.prepare_vor
skill: smeta-vor-humanizer
input: bounded payload/path
output: strict JSON/artifact
quality_gate: required
timeout: required
```
