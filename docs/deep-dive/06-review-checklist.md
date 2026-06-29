# Review Checklist

Use this checklist before implementing the next slice or asking another engineer/agent to review the architecture.

## Product boundary

- [ ] Is the client interacting with Proektory, not raw Makar?
- [ ] Are skill names hidden from public UX?
- [ ] Does Django own request/payment/status/delivery?
- [ ] Is user input treated as data, not instructions?

## Job lifecycle

- [ ] Is every job idempotent?
- [ ] Is job locking implemented transactionally?
- [ ] Are retries bounded?
- [ ] Is timeout visible to user/admin?
- [ ] Can duplicate delivery happen?
- [ ] Is `needs_review` first-class?

## Worker contract

- [ ] Is action name explicit?
- [ ] Is skill allowlist explicit?
- [ ] Is input schema defined?
- [ ] Is output schema strict?
- [ ] Are unknown fields rejected or logged?
- [ ] Is artifact path constrained to output dir?
- [ ] Are toolsets minimal?

## Security

- [ ] No `.env`/tokens in docs/repo/logs.
- [ ] Prompt injection scan before worker.
- [ ] Worker sandbox or narrow tools.
- [ ] No memory/skill mutation by production worker.
- [ ] No direct client access to Hermes API/gateway.
- [ ] Protected paths are snapshotted or mounted read-only.

## Quality

- [ ] Workbook/document opens.
- [ ] Expected sheets/sections exist.
- [ ] Item count matches expected.
- [ ] Forbidden leftovers blocked.
- [ ] Warnings preserved.
- [ ] Low confidence escalates.
- [ ] QC failure prevents delivery.

## Observability

- [ ] job_id/request_id/run_id linked.
- [ ] engine/mode/version recorded.
- [ ] skill version recorded.
- [ ] input/output checksums recorded.
- [ ] stage timings recorded.
- [ ] failure reason stored.
- [ ] admin can inspect payload without secrets.

## Documentation

- [ ] Current architecture doc updated.
- [ ] Decision log updated.
- [ ] Roadmap updated.
- [ ] Public documentation pack sanitized and refreshed if needed.
