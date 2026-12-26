---
name: agent-brief-builder
description: Use before dispatching any Claude, Codex, headless job, executor or subagent. Write the 9-block brief (goal, read first, scope, locked, hard no's, tooling, research floor, proof, model and cost).
license: MIT
---
# Agent brief builder

Use before dispatching any coding agent, headless job, executor or subagent. Vague briefs cost whole rounds. Past failures: a round lost two tries to a file-encoding glitch and a bad path that the project rules already covered; a plan writer never read the research; a "research deeply" brief came back as first-link answers.

See the [filled-in brief for a command-line setup guide](example-brief.md).

## The 9 blocks (every brief has all 9)
Write them in plain order, 1 to 9. The gate block and the 3 proof lines in block 8 stay pasted word for word. Link rubrics and long rules by path instead of pasting prose; never link away the proof lines or the 2-fail stop.

1. **Goal + why + the owner's words.** One line of goal, one line of why, and the owner's exact quote if they said something.
2. **Read first.** Exact paths to the task/spec (a task is one unit of work handed to an agent), prior DONE reports, critic notes, research and the repo README. "Build on this, don't redo it." List prior audits, research and DONE files for this job; the worker builds only the delta.
3. **Scope, in priority order.** Numbered. "Do the first ones fully before the rest." An explicit **Out of scope** line.
4. **LOCKED / don't touch.** Files that must stay byte-identical (with the check command), other agents' branches/worktrees, other projects, shared folders.
5. **Hard no's.** No push, merge, rebase, force-push, history rewrite or `--no-verify` unless the owner says so (a push also needs an outside critic at the bar, or the launch). No spend or paid buttons. No secrets (never read credential files, key files or `.env`; never print API keys). No scheduled tasks, startup entries or services. Never kill a shared terminal host or any process it didn't start. The orchestrator writes no code. **Workers stop after 2 failed tries on any one problem and write what broke, what still works and the smallest fix; the orchestrator then changes the worker or approach once.**
6. **Tooling preflight.** UTF-8 without BOM (`[IO.File]::WriteAllText(path, text, (New-Object Text.UTF8Encoding $false))`, first 3 bytes not `ef bb bf`), LF. Scratch only in a scratch folder outside the repo. Quoted paths with spaces. For headless CLIs, point at a prompt FILE instead of multi-line quoted text. RAM check (keep 2.5 GB+ free; heavy editors may need more). GUI: take the GUI lock, then free it. Target an app window by the pid the job started. Lean headless calls: pure text calls (summaries, text-only grading) can drop tools and MCP servers (measured on one setup: 21,530 to 2,181 startup tokens); critics that open files get only the read/search tools they use; builders keep full tools and MCP. Never use a flag that skips account login.
7. **Research floor** (research jobs only). Paste the source floor word for word from [`deep-research-before-task`](https://github.com/arcade-kitten/no-fake-done), if installed: about 10 real sources with a good mix (official pages, real users, negative results), numbers with dates, options table, star pick, still-unknown list.
8. **Proof + report.** Exact proof list ([`verify-before-done`](https://github.com/arcade-kitten/no-fake-done), if installed): test command and "0 failed", capture names, paths and viewport, manifest with no BOM, check command. Any brief that touches a screen lists the visual ship gate in its proof block: real phone + desktop shots side by side with the live version, zero dev-jargon paragraphs, zero duplicate sections, zero nav overlap, outside visual critic at the bar, then the owner's eye. Before the DONE report, close every browser, server or app you started (by pid) and report free RAM in GB. Exact DONE report path (overwrite) and its fields: Result DONE/PARTIAL/STOPPED, model, scope items met vs not, test line, commits, pids started/stopped, what needs the owner's call. Always include this gate-order block in block 8:
   The build-workflow-gates skill lives in [no-fake-done](https://github.com/arcade-kitten/no-fake-done), if installed.
   ```
   Build workflow gates (build-workflow-gates, in order, proof at each): 1 notes + skills, 2 research, 3 inputs + refs, 4 plan, 5 build, 6 critic at the bar (builders skip self-review), 7 owner's eye. Do not start a gate before the one before it has proof.
   Search the project notes first. Load every matching skill.
   End the DONE report with these 3 proof lines:
   NOTES-READ: <absolute paths of the notes you opened>
   SKILLS-USED: <skill slugs you loaded>
   RESEARCH: <tier, source count, 2-3 findings that change the build>
   The runner's done-gate marks a report NOT-DONE if these are missing. NOTES-READ names real notes, SKILLS-USED names real skills, RESEARCH says the tier or `skipped, reason`. Critic briefs need NOTES-READ and SKILLS-USED too.
   ```
9. **Model, account, cost.** An account is one signed-in login for an agent tool. Match BOTH model and reasoning effort to how hard the job is; never the top model at high effort on routine work. Use the strongest model for hard builds, hard bugs and integration folds, a mid model for normal tasks, and a small fast model for small tasks, scripts, checklists and routine critics; switch up after a failed try. Write the model, the effort and one line of why in the brief. Pick the account from the project's official account list. Critics follow the same rule: routine critics on a cheaper model at medium effort, final critics and visual finals on the strongest. Any cloud run over the owner's cost cap needs their OK BEFORE dispatch.

## Shape
- Header: `# <Tool> brief - <project> <task/slug> (<model>)`, then a date line and "Written by: <orchestrator>".
- Plain words. Bullets over prose. Show the owner the brief before launch? No, just the one-line launch note; yes for Deep research or anything that costs money. Keep it as short as the job allows and link files instead of pasting.
- Save it to the project's handoffs folder, UTF-8 no BOM. The launcher points at the file.
- Keep one exemplar brief that has all 9 blocks: branch rules, read-first list, LOCKED files with a diff check, prioritized scope, the test list, the capture method, GUI/RAM/process rules, hard rules, done criteria and the DONE report fields.

## Launch
- Pick the account by remaining usage, from the status account table.
- Launch it as its own tab or window. Record the pid, account, repo, log path and start time in the job registry (`pc-job-safety`).
- Within 2 minutes, confirm the log is advancing. Report one line: what's running, on which account, and the ETA. No check-ins while it runs until it's done, stuck or needs an OK.

## When the result lands
Read the DONE report AND the artifacts ([`verify-before-done`](https://github.com/arcade-kitten/no-fake-done), if installed). A worker's "done" is a proposal. If it failed twice on the same thing, don't relaunch the same brief: change the model or the approach, or ask the owner.

## Self-check before dispatch
- [ ] All 9 blocks are present, and the scope is in priority order with an Out of scope line.
- [ ] Read-first paths exist (checked) and include the prior DONE/critic notes.
- [ ] LOCKED list has a check command.
- [ ] Encoding, scratch path, RAM and GUI lock lines are present.
- [ ] Stop-after-2-fails and no-push lines are present.
- [ ] Proof list and DONE report path/fields are exact.
- [ ] Model and account are picked with a reason; cost under the cap, or the OK is recorded.
- [ ] No secrets or secret file contents are in the brief.
- [ ] Block 8 includes the gate-order block and the literal proof lines.
