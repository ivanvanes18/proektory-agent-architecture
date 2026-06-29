# Unknowns and Open Questions

## A. Execution architecture

1. Should the main VOR runtime stay bounded-agent protocol or move quickly to executable skill action?
2. Where should canonical VOR naming logic live?
   - Django service?
   - Hermes skill references?
   - skill scripts?
   - separate Python package imported by both?
3. Can Hermes skill package be treated as versioned production dependency?
4. How should skill versions be pinned per job for auditability?
5. How to make Makar output reproducible enough for paid user jobs?

## B. Worker interface

1. CLI one-shot or Hermes API `/v1/runs`?
2. If API Runs: how to pass files, since non-image file upload is not supported directly?
3. Should Django poll runs/events or use background bridge?
4. How to represent run cancellation and retries in Django DB?
5. Should approvals be surfaced in Django Admin?

## C. Security

1. Is `file,terminal,--yolo` acceptable even temporarily?
2. What is the minimum toolset Makar actually needs for VOR?
3. Can VOR be executed without terminal tool at all via explicit action runner?
4. What sandbox boundary is enough for first testers?
   - same host limited user;
   - Docker;
   - VM;
   - remote worker.
5. How to prevent user-uploaded files from influencing agent beyond data extraction?
6. How to scan XLSX comments/formulas/metadata for prompt injection?
7. What should be redacted from logs/artifacts before admin review?

## D. Product reliability

1. What is acceptable processing time for first VOR module?
2. What happens if job times out after payment?
3. How many retries are safe?
4. What is the user-visible state on `needs_review`?
5. Should warnings block delivery or be delivered with disclaimers?
6. What is the SLA for manual review?

## E. Quality gates

1. Is action-prefix rule always correct for landscaping and mixed documents?
2. How to distinguish equipment/material lines that should become work items from procurement/spec rows?
3. How to preserve warnings in final XLSX/sidecar report?
4. How to compare output against direct skill output without circular validation?
5. What test corpus is enough to trust VOR output?

## F. PD linking

1. How to build PDIndex from real PDFs/DWGs/source docs automatically?
2. How to avoid hallucinated sheet links?
3. What confidence threshold is enough to fill PD columns automatically?
4. Should low-confidence PD links be blank or go to review?
5. How to represent multiple possible sheets for one work row?

## G. Payments and commercial launch

1. Should first testers use free access, fake payment, or real payment sandbox?
2. How to handle refunds if QC fails?
3. What is pricing based on: rows, complexity, file types, review needed?
4. What is the exact product promise?
   - “prepare import XLSX” only;
   - “make VOR readable”;
   - “link PD sheets”;
   - “expert checked”.

## H. Direct Makar bot

1. Is internal operator bot worth building before Django Admin queue?
2. Should Makar bot be a separate Telegram bot or commands inside Proektory admin mode?
3. What actions should operator bot be allowed to trigger?
4. How to guarantee it never talks to clients directly?

## I. Documentation and audit

1. Which docs are canonical after each implementation slice?
2. How to keep public repo synchronized with private/live project without leaking secrets?
3. Should every production job include link to action contract version?
4. Should quality failures produce public-safe anonymized case notes?
