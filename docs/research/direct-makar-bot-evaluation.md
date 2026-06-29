# Direct Makar Telegram Bot Evaluation

## Question

Can we connect Makar directly to Telegram with buttons and make it the public Proektory bot?

## Verdict

Not recommended as the public client product path. Recommended only as an internal operator/admin console.

## Why direct public bot is attractive

- Looks simpler.
- More “agent-like”.
- Fewer product screens at first glance.
- Buttons can restrict user input.

## Why it is weaker

Buttons restrict intake UX but do not solve execution architecture. After a button click the system still needs:

- request storage;
- file storage;
- payment/free access;
- job lock;
- action routing;
- timeout/retry;
- artifact contract;
- QC;
- delivery;
- audit;
- review state.

If these are implemented inside Hermes gateway, we rebuild Proektory in the wrong layer.

## Recommended hybrid

```text
Public client bot = Proektory / Django
Internal operator bot = Makar / Hermes, only for Ivan/admins
```

Internal Makar bot can show:

- queue;
- job details;
- run/rerun;
- QC results;
- needs_review;
- artifact link/path;
- operator summary.

It should not expose the client directly to raw agent runtime.
