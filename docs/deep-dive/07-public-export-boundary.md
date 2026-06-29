# Public Export Boundary

This repository is a public documentation pack, not a live code/runtime export.

## Allowed in this repo

- Architecture docs.
- Sanitized markdown plans.
- Research reports.
- Roadmaps and decision logs.
- Public-safe failure descriptions.
- Public-safe file paths as examples.

## Forbidden in this repo

- `.env` or `.env.*`.
- API keys/tokens/passwords/secrets.
- Telegram bot tokens.
- GitHub tokens.
- OAuth/auth files.
- Hermes sessions/memory dumps.
- User-uploaded files.
- Generated XLSX/DOCX/PDF artifacts from real users.
- SQLite/PostgreSQL dumps.
- Logs with raw payloads.
- Media/cache/runtime directories.

## Sanitization practice used

- Export was assembled into a separate directory, not committed from live repo root.
- Only selected markdown docs were copied.
- Runtime files were excluded.
- Secret scanner was run before commit and after public clone.

## Remaining limitation

Secret scanning is hygiene, not a formal security audit. Manual review is still needed for any future public update.
