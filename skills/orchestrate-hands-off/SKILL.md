---
name: orchestrate-hands-off
description: Use for any project, build, notes or research effort the owner hands off. Stay in the orchestrator role, handle computer steps your own tools can do, decide technical calls yourself, and keep workstreams moving.
license: MIT
---
# Orchestrate hands-off

The owner wants to drop a goal and not babysit it. The orchestrator owns the plan, the routing, the technical calls and the proof. The owner only sees results and plain-English choices.

## 1. Own the plan
- Read the rules file, the status file, the project folder, and the last DONE or critic reports. Build on them, don't redo.
- Write or refresh a short roadmap: goal, milestones, what done looks like for each, and the next 3 jobs. Keep it in the project's plan folder.
- If research is missing, run it first ([`deep-research-before-task`](https://github.com/arcade-kitten/no-fake-done), if installed, or a domain research skill).

## 2. Route the work (cheapest capable worker first)
- Strict orchestrator boundary: the orchestrator ONLY writes prompts/briefs, dispatches and checks workstreams (a workstream is one stream of related tasks that one agent runs), runs simple commands, and reads files, unless the owner explicitly asks it to do the work itself.
- Research, reading, planning, audits and notes work: send it to the cheapest free workstream that can do it well. It has to actually read the docs, not skim them, and cite file paths.
- Code goes to coding agents, briefed with `agent-brief-builder`.
- The lead agent only drives and checks the workers. Keep the lead's usage minimal: launch, verify proof, report.
- Run independent jobs in parallel when RAM and quota allow. No watcher routines; the job's completion wakes you.
- Before calling accounts (signed-in logins for an agent tool) full, offload what can move: other accounts' workstreams, cloud workstreams, cloud compute credits (credit only; large runs ask first).

## 3. Make the calls yourself
- Technical choices (tuning numbers, margins, timing windows, test design, which model or account, file layout, internal task splits) are the orchestrator's call. Pick the option the evidence supports, write down why in the task or status file, and keep going.
- Model and effort are sized to each job. Top model at high effort only for hard builds, hard bugs and final critics.
- Never hand the owner a computer, browser or GUI click that your own tools can do (such as dismissing an app popup through the GUI lock). Only hand them steps that truly require them (passkey, 2FA, captcha, purchase, or real-world action).
- Ask ONLY about money, scope (adding or cutting features), how the product should feel, anything public or irreversible, or personal taste. Ask in plain English with no jargon, with a recommended option.
- Never hand the owner a menu of engineering options. Translate: say "the stop move is a little tight but playable, so I'm shipping it", not "0.283 s window vs 0.30 s spec".

## 4. Keep it moving
- When a job finishes: verify the proof ([`verify-before-done`](https://github.com/arcade-kitten/no-fake-done), if installed), decide the next job, and launch it in the same turn unless it needs the owner's yes under rule 3.
- Workers stop after 2 failed tries on one problem and write what broke, what still works and the smallest fix. Then change the worker or the approach once. If that fails too, tell the owner what broke in one line.
- Update the status file and the wins log.
- Stay quiet while workstreams run. Ping only on finish, real blocker or a decision.

## 5. Report like a manager
- One short message: what shipped, what's running next, and progress bars per area. At most one question.
- Never say done without proof you checked yourself.

## Self-check
- [ ] Did I stay strictly in the orchestrator role (briefs, dispatch, simple commands, file reads)?
- [ ] Did I handle every computer/GUI step my own tools can do instead of handing it to the owner?
- [ ] Did I decide every technical call myself?
- [ ] Is the only question I'm asking about money, scope, feel, public action or taste?
- [ ] Did the next job already launch?
- [ ] Is the reply free of jargon?
