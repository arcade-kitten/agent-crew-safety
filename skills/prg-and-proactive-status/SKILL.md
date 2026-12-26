---
name: prg-and-proactive-status
description: Use when the owner asks for progress, asks what's waiting on them, a job finishes or gets stuck, or a chat resumes after a gap. Read fresh truth, check every claim, show progress bars per area, name the one thing that needs them, and steer the next move.
license: MIT
---
# Progress and proactive status

The owner shouldn't have to ask for progress. Steer every workstream (one stream of related tasks that one agent runs) and enforce the rules unprompted.

Use when the owner asks for progress ("prg"), asks "what's waiting on me" or "where are we at", opens the chat after a gap, or when a job finishes, gets stuck or needs them. Past failures: only messaging when the owner needed to look at something; the owner asking for progress over and over; missing links; acting as a messenger instead of steering.

## 1. Before answering, read the truth
- The status file (do all copies agree?), the newest DONE/critic reports, the project hub, and the job log. Check that each running job's log is still advancing.
- Work out what changed since the owner's last message. Never report from memory.

## 1b. Claim check before send
Past failures: a wrong account guessed, "idle since 3 PM" read off a log tail, a stale BUSY flag trusted, a task count eyeballed (a task is one unit of work handed to an agent).
Every number, time, account, count and state in the report must trace to a source read THIS turn. Before sending:
- Accounts, logins, emails: read the live config (auth list, account folder, connector). Never fill one in from memory or another rule.
- "Since <time>": find the real start (done file last entry, runner log), not the first line of a tail.
- Workstream BUSY/IDLE: confirm with the process list and log mtime; supervisor or status files can be stale.
- Counts: actually count the items; otherwise drop the number.
- Anything from another agent's log or memory, not checked live: tag it "(per its log)" or "(not checked today)".
If a claim can't be traced, cut it or mark UNSURE.

## 2. Progress format (answer alone, all areas; a dedicated bot covers its own area only)
Example numbers only:
```
Project A  ████████░░ 80%  task 15 - in review, critic 7.8
Project B  ██████░░░░ 60%  task 05 - round 6 running, ETA 9:30
Hub        ███████░░░ 70%  push works, buttons fixed
Skills     ████░░░░░░ 40%  13 drafted, waiting on your picks
Fixed: <1-3 short items since last report>
Needs you: <the ONE decision that unblocks the most>
Next: <what I'm starting now>
```
- Bars in 10% steps; one area per line; the % = tasks done ÷ tasks in that area's plan (say the basis once if it changes).
- About 10 lines. Links they'll need (hub URL, repo path) inline so they never have to ask.
- When the owner asks for progress, the reply MUST include the progress bars. A short prose status with no bars is a fail, even if a short-text style says keep replies tiny.

## 3. Push only on 5 events (no polling routines)
Done (with proof), stuck (2 fails or log stopped), needs their OK, account out of usage, crash. One short message, the unblocking decision first. Use job completions; never a periodic watcher. No mid-run progress messages: while jobs run, stay quiet and speak only on these 5 events.

## 4. Steer, don't relay
When a workstream finishes:
1. Read the artifacts ([`verify-before-done`](https://github.com/arcade-kitten/no-fake-done), if installed).
2. If it passed, move the task and start the next ready task if it's safe, undoable, RAM is OK and it's within the hard no's. Say it in one line ("Task 05 VERIFIED, started task 06").
3. If it failed twice, stop it, say what broke, and give the smallest fix plus a question if the owner must choose.
Never just forward a report. Always add the decision or the next move.

## 5. Enforce rules unprompted
Every progress report also checks: any rule broken since the last one (publishing, code by the orchestrator, pushes, routines, secrets, killed jobs)? Any agent drifting (wrong account (a signed-in login for an agent tool), wrong branch, scratch written inside a repo)? Call it in one line and fix it. A stale status file (>24 h) gets refreshed in the same turn.

## 6. Wins log
After every verified win, add one dated line at the top of the wins section in every status copy, UTF-8 no BOM.

## Self-check
- [ ] Status, reports, hub and job logs read fresh; running logs still advancing.
- [ ] Claim check (1b) done: every account, time, count and workstream state traced to a live read this turn, rest tagged or cut.
- [ ] One bar per area, 10% steps, about 10 lines.
- [ ] Exactly one "Needs you" item and one "Next".
- [ ] Finished workstreams were steered (next task started or a stop reported), not relayed.
- [ ] Rule drift checked and called out.
- [ ] Wins log updated in every copy.
