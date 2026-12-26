# Codex brief - Row Count setup guide (GPT-5 mini)

December 26, 2026

Written by: Project coordinator

This example uses a fictional project. All paths below are relative to its repository root.

## 1. Goal + why + the owner's words

**Goal:** Expand the stub in `docs/setup.md` so a first-time user can count the rows in the sample CSV file.

**Why:** The current README shows the command but leaves readers guessing whether the header counts.

**Owner:** “Show me how to run it from a fresh checkout and what I should see.”

## 2. Read first

Build on this work. Do not repeat the earlier audit.

- `notes/setup-task.md` and `README.md` give the audience and supported Python version.
- `reports/cli-DONE.md` and `notes/cli-review.md` record the working command and the missing explanation.
- `notes/setup-audit.md` confirms there are no dependencies to install.
- `examples/fruit.csv` and `tests/test_count.py` show why the header is excluded.

## 3. Scope, in priority order

Finish each step before moving to the next. Work on the existing `docs/setup` branch.

1. Start `docs/setup.md` with the Python 3.11 or newer requirement. Tell readers to open a terminal in the repository root and run `python3 --version`.
2. Show `python3 -B -m rowcount examples/fruit.csv` and its exact output, `2 rows`. Explain that the file has one header and two data rows.
3. Add one troubleshooting tip for a missing sample file. Check the working directory before changing the command.

**Out of scope:** Installation packages, CLI changes, new sample files and edits to the README.

## 4. LOCKED / don't touch

Only edit `docs/setup.md` in the repository. Keep all other tracked files byte-identical. Leave other branches, worktrees, projects and shared folders alone.

Run `git diff --exit-code HEAD -- . ':(exclude)docs/setup.md'` before and after the edit. Expect no output and exit code 0. Check `git status --short` for untracked files. If there are unrelated changes, stop and report them without resetting anything.

## 5. Hard no's

- No commits, pushes, merges, rebases, force-pushes, history rewrites or `--no-verify`.
- No spending, paid upgrades, scheduled tasks, startup entries or services.
- Never read credential files, key files, auth files or `.env`. Never print secrets.
- Never kill a shared terminal host or any process you did not start. The coordinator writes no code.
- Stop after 2 failed tries on any one problem. Write what broke, what still works and the smallest fix. The coordinator may change the worker or approach once.

## 6. Tooling preflight

- Save text as UTF-8 without a BOM, with LF line endings. Quote paths that contain spaces.
- Use only `../scratch/rowcount-setup/` for scratch files. Pass `../handoffs/rowcount-setup.md` as the prompt file for the headless run. Keep normal sign-in enabled.
- Check available RAM with `free -h`. Keep at least 2.5 GB free. Record the job's process ID at launch.
- Work in the terminal. If a GUI becomes necessary, take the GUI lock, target only the window you started by process ID and release the lock immediately afterward.

## 7. Research floor

Skip outside research. Use the setup audit, sample file and local test results. If the command disagrees with the audit, report the mismatch and leave the code alone.

## 8. Proof + report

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

- From the repository root, run the two commands exactly as printed in the guide. Save the version and count in `../scratch/rowcount-setup/run.txt`. Require Python 3.11 or newer, exit code 0 for both commands and exactly `2 rows` on the count line.
- Run `python3 -B -m unittest discover -s tests -v`. Save both output streams in `../scratch/rowcount-setup/tests.txt`. Require all 6 baseline tests and a final `OK`. Report `6 passed, 0 failed` only if all six ran and passed.
- Repeat the checks in block 4. Run `git diff --check HEAD -- docs/setup.md` and require no warnings. Use `od -An -tx1 -N3 docs/setup.md` to confirm the first three bytes are not `ef bb bf`.
- Have an independent reviewer follow the guide from a fresh checkout with the draft copied in. Require at least 7.5/10 for accuracy and clarity. Show the owner the guide and the review notes.
- Use the recorded process IDs to close any apps, servers or browsers you started. Record free RAM in GB.

Overwrite `../reports/rowcount-setup-DONE.md`. Include the result (DONE, PARTIAL or STOPPED), model and effort, scope items met and missed, test summary, capture paths, locked-file and encoding checks, critic score and notes, commits (none), process IDs started and stopped, free RAM and any decision left to the owner. End with the three proof lines above, using the actual notes, skills and research decision.

## 9. Model, account, cost

Use GPT-5 mini at medium effort. The command already works, and the task is a short guide with a fixed test suite. Use the approved documentation account selected from the project roster for its remaining quota. The spending cap is $0. If the included quota runs out, stop and report it.
