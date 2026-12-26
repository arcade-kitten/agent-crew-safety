---
name: quota-guard
description: Use when an API returns rate-limit or quota errors (HTTP 429), or credits run low. Stop work instead of retrying into the quota.
license: MIT
---
# Quota guard

Use when an API critic, model or generation service returns 429 or runs out of credits.

## Steps
1. On HTTP 429: sleep 60s once; after 3 consecutive 429s, STOP and write the reason in the job's status note.
2. Never spin parallel critic storms; space calls (for example 60s apart).
3. Record the quota state in the project log if a milestone is blocked.

## Guardrails
- No paid tier upgrades mid-job. No further spend after a stop.

## Self-check
- [ ] Retries are bounded; the stop reason is written down.
