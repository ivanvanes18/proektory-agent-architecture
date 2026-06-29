# Confidence and Validation Plan

## Goal

Before showing Proektory to test users, we need evidence that the contour works end-to-end, not just green unit tests.

## Confidence levels

### Level 0 — concept only

- Architecture described.
- No live job proof.

### Level 1 — local deterministic proof

- Input file processed locally.
- Output artifact exists.
- Unit tests pass.

### Level 2 — local product proof

- Telegram upload creates request/job.
- Worker processes job.
- Quality gate passes.
- Bot delivers artifact.
- Status events and artifacts recorded.

### Level 3 — adversarial proof

- Prompt injection samples blocked.
- Invalid files rejected.
- Timeout path handled.
- QC fail path sends `needs_review` not bad artifact.
- Duplicate processing prevented.

### Level 4 — tester proof

- External tester uses bot without admin commands.
- Free/payment path works.
- Multiple real files processed.
- Failures are visible and recoverable.

## Minimum test corpus for VOR

Need a curated corpus:

1. Simple clean VOR.
2. Real OДИ file with section rows.
3. File with equipment/material resource rows.
4. File with additive norm rows.
5. Landscaping file.
6. Dirty estimate export with norm leftovers.
7. File with missing unit/quantity.
8. File with prompt injection cells.
9. File requiring PD linking.
10. Large file near size/time boundary.

Each case should have:

- input file hash;
- expected item count;
- expected section preservation;
- expected warnings;
- expected QC status;
- expected delivery/review state;
- artifact hash or stable structural snapshot.

## Required checks per job

```text
precheck_passed
prompt_injection_scan_passed_or_blocked
worker_started
worker_finished_or_timeout
json_schema_valid
artifact_exists
artifact_opens
quality_gate_pass_or_review
status_events_written
job_locked_once
artifact_recorded_once
delivery_sent_once
```

## Evidence to store

- `ProjectRequest.id`
- `ProcessingJob.id`
- `GenerationRun.id`
- engine/mode/version
- skill names and versions
- input file checksum
- output file checksum
- timings
- warnings
- QC payload
- delivery API result

## Failure policy

Never silently send weak output.

```text
worker timeout → needs_review / failed with user-visible message
schema invalid → needs_review / failed
QC fail → needs_review, no client delivery
prompt injection detected → needs_review, worker not launched
duplicate job lock conflict → no duplicate delivery
```

## Tester launch gate

Do not invite testers until:

- at least 5 real VOR files pass Level 2;
- at least 3 bad/adversarial files correctly fail/review;
- duplicate processing is blocked;
- runtime bot is restarted and verified;
- public UX text does not mention Makar/internal skill names;
- no manual admin command is needed for happy path.
