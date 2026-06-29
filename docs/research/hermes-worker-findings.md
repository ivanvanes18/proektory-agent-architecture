# Hermes Worker Findings for Proektory

## What Hermes is good for here

- Separate profile for Makar (`proektory`).
- Preload allowed skills.
- Run one-shot tasks from Django worker.
- Use API Runs later for progress/approval.
- Keep Makar internal and non-user-facing.

## What Hermes should not own

- Customer identity/auth.
- Payments.
- Request lifecycle source of truth.
- Direct delivery to client.
- Public skill selection.
- User-file trust decisions.

## Required controls

- profile-specific `SOUL.md` / `AGENTS.md`;
- skill allowlist;
- bounded toolsets;
- stable workdir / sandbox;
- JSON schema validation;
- timeout and process cleanup;
- protected paths;
- prompt-injection scan before worker;
- quality gate after worker;
- no memory/skill mutation in production worker.

## Known limitation

A Hermes skill is not automatically an executable backend function. If production requires deterministic artifact generation, the skill package should expose an explicit action runner such as `prepare_vor.py`.
