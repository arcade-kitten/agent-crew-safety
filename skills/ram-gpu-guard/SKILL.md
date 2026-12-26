---
name: ram-gpu-guard
description: Use before starting a heavy agent workstream (one stream of related tasks that one agent runs), render or editor on a shared computer. Require a free-RAM floor, keep background jobs from popping windows, and abort heavy jobs if free RAM drops under the floor.
license: MIT
---
# RAM and GPU guard

Use before starting workstreams, renders or heavy editors on a computer the owner also uses.

## Steps
1. Check free RAM (Windows example: `Get-CimInstance Win32_OperatingSystem` FreePhysicalMemory; macOS: `vm_stat`; Linux: `free -m`). Require a floor (for example 2.5 GB free; heavy editors may need more). Log the free GB.
2. Start background jobs hidden, so no visible terminal window pops up on the owner's screen.
3. Abort heavy renders or model jobs if free RAM drops under the threshold.

## Guardrails
- Nothing visible on the owner's screen from background jobs unless they asked.
- One heavy GPU job at a time.

## Self-check
- [ ] Free RAM logged before launch and above the floor.
- [ ] Background jobs started hidden.
