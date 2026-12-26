---
name: secret-guard
description: Use whenever logs, reports, skills, commits or shared notes are written. Never print API keys, tokens, passwords or .env contents.
license: MIT
---
# Secret guard

## Steps
1. Read secrets only via environment variables at runtime.
2. Redact secrets in status files and reports. If a job needs a sign-in, write NEEDS SIGNIN instead of a credential.
3. Scan proof files before attaching them to shared notes or commits.

## Guardrails
- Keys and tokens live in environment variables or a password manager only.
- Never read credential files just to check them; use presence/size checks.

## Self-check
- [ ] Output scanned for keys, tokens, passwords and codes before sharing.
