# agent-crew-safety

Agent skills for running a crew of AI agents safely on a computer you also use: good briefs, no killed jobs, no leaked secrets, no runaway spend.

## What it does

Markdown playbooks for the agent that coordinates other agents. They cover writing a 9-block brief, protecting shared processes and the GUI, orchestrating without babysitting, honest progress reports with bars, searching project notes first, guarding RAM and GPU, stopping on quota errors, and keeping secrets out of logs.

Who it's for: People who run several coding agents in parallel (Claude Code, Codex, Cursor and others) on one machine and want them to stop stepping on each other.

Words used in these skills: an **account** is one signed-in login for an agent tool (some tools call this a seat). A **task** is one unit of work handed to an agent (sometimes tracked as a card). A **workstream** is one stream of related tasks that one agent or account runs, such as one project area (sometimes called a lane).

## Install

One line, works across agents:

```bash
npx skills add arcade-kitten/agent-crew-safety
```

Or copy the folders by hand:

- **Claude Code:** copy the folders in `skills/` into `.claude/skills/` in your project (or `~/.claude/skills/` for all projects). You can also package them as a plugin.
- **Codex:** copy the folders in `skills/` into `.agents/skills/` in your project (or `~/.agents/skills/`).
- **Cursor:** copy the folders in `skills/` into `.cursor/skills/` or `.agents/skills/` in your project.

Each skill is a folder with a `SKILL.md` in the [Agent Skills](https://agentskills.io/specification) format, so the same files work in any agent that reads it.

## Skills

| Skill | What it does |
|---|---|
| [`agent-brief-builder`](skills/agent-brief-builder/SKILL.md) | The 9-block brief: goal, read first, scope, locked, hard no's, tooling, research, proof, model and cost. |
| [`pc-job-safety`](skills/pc-job-safety/SKILL.md) | Never kill a shared terminal host, check child processes, take the GUI lock, log every launch. |
| [`orchestrate-hands-off`](skills/orchestrate-hands-off/SKILL.md) | Stay in the orchestrator role, decide technical calls, keep workstreams moving. |
| [`prg-and-proactive-status`](skills/prg-and-proactive-status/SKILL.md) | Fresh truth, claim checks, progress bars per area, one thing that needs the owner. |
| [`notes-first-answer`](skills/notes-first-answer/SKILL.md) | Search project notes and the shared board before answering, cite the notes. |
| [`ram-gpu-guard`](skills/ram-gpu-guard/SKILL.md) | Require a free-RAM floor and keep background jobs off the owner's screen. |
| [`quota-guard`](skills/quota-guard/SKILL.md) | Stop on repeated rate-limit errors instead of retrying into the quota. |
| [`secret-guard`](skills/secret-guard/SKILL.md) | Keep keys, tokens and .env contents out of logs, reports and commits. |

## Contributing

Outside contributions are welcome, including small ones like fixing wording, adding an example, or adapting a step to another tool.

1. Open an issue first if the change is bigger than a typo, so we can agree on it.
2. Fork the repo and make a branch.
3. Keep each skill in its own folder with a `SKILL.md`. The frontmatter `name` must be lowercase with hyphens and match the folder name, and `description` must say when to use it.
4. Keep personal details out: no real names, emails, file paths, account names or secrets. Use generic placeholders.
5. Keep the technique concrete: steps, checks and proof, not vague advice.
6. Open a pull request that says what changed and why. Screenshots or example outputs help.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details and [ISSUES-TO-OPEN.md](ISSUES-TO-OPEN.md) for good first issues.

Good additions: a workstream handoff template, a shared board format, a cost-cap checklist.

## License

[MIT](LICENSE)
