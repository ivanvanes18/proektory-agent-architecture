# Hard Problems and Failures

Этот документ специально фиксирует не только успехи, но и то, где всё ломалось.

## 1. Free-form Makar artifact generation was unstable

Hypothesis:

```text
Give Makar the XLSX file and prompt: apply smeta-vor-humanizer and return XLSX artifact.
```

Observed problems:

- timeouts 240–300 seconds;
- agent searched broad filesystem instead of using known skill paths;
- agent could wait for approvals if terminal actions were required;
- agent could create an artifact that passed a weak validator but failed product quality gate;
- increasing prompt strictness sometimes increased agent-loop timeouts.

Conclusion:

Free-form full-agent artifact mode is not production-ready as the main customer path.

## 2. Prompt strictness vs completion reliability

A stricter prompt seems safer, but in practice it can cause:

- more document reading;
- more tool calls;
- more self-check loops;
- longer runtime;
- timeout before artifact.

This is why “just write better SOUL/AGENTS.md” is helpful but not sufficient.

## 3. Skill validator was not enough

A generated workbook could pass `smeta-vor-humanizer` validator but fail product QC.

Example class:

- raw fragments like `масса: до 5 кг` could remain;
- item names could fail action-prefix rule;
- output looked technically valid but not product-ready.

Conclusion:

Product QC must remain outside the agent/skill as a hard gate before delivery.

## 4. Documentation/context failure

A major process failure happened: established project docs existed, but work drifted from chat fragments instead of re-reading canonical docs first.

Impact:

- wrong assumptions about intended architecture;
- repeated debate about already-decided “Hermes as internal worker” model;
- loss of time and trust.

Correction:

For serious Proektory work, mandatory preflight:

```text
AGENTS.md → PRODUCT_PLAN → IMPLEMENTATION_PROGRESS → HERMES_SKILL_INTEGRATION_PLAN → relevant docs/code → only then plan/code
```

## 5. Bounded protocol tension

The bounded protocol is stable, but philosophically uncomfortable:

```text
Django parses/renders; Makar normalizes rows.
```

This raises the question:

- is Makar really executing the skill?
- or is Django gradually becoming the real implementation?

This tension is real. The clean long-term answer is executable skill action runner.

## 6. `--yolo` / approvals problem

Headless backend workers cannot wait for human approval prompts. If Hermes terminal/file tools need approvals, the process may hang or timeout.

Temporary workaround:

- use `--yolo` in backend worker.

Risk:

- wider blast radius if toolsets are broad.

Better solution:

- avoid raw terminal where possible;
- expose narrow action tools/runners;
- sandbox worker;
- use approvals only through explicit admin UI for high-risk actions.

## 7. Profile is not sandbox

Hermes profile isolates config/memory/skills/sessions, but not filesystem permissions on local backend.

Risk:

```text
profile `proektory` + local terminal backend = same OS-user file access unless sandboxed
```

Need:

- Docker/VM/separate OS-user;
- limited mounts;
- strict workdir;
- minimized toolsets.

## 8. Prompt injection scanner is only heuristic

Current scanner catches obvious prompt-injection patterns, but cannot be considered complete.

Known gaps:

- Russian prompt injection phrases;
- obfuscated/split-cell instructions;
- formulas/comments/metadata;
- image-based content;
- encoded payloads;
- novel instruction attacks.

Conclusion:

Scanner is first gate, not security boundary. Need least privilege and QC.

## 9. Job processing boundary still not ideal

Some flows processed jobs close to Telegram runtime/admin command path. Production should have separate worker process/queue.

Risk:

- long-running processing affects bot responsiveness;
- retries/recovery harder;
- concurrency risks.

## 10. Current documentation is still split

Public repo now collects docs, but canonical live implementation docs still live in `smeta-service`.

Risk:

- public architecture pack becomes stale if not updated after changes.

Need:

- update protocol;
- link docs to commits/releases;
- possibly generate public pack from source docs.
