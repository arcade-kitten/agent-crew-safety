---
name: pc-job-safety
description: Use before closing windows, killing processes, launching or relaunching jobs on a shared computer, or using its GUI. Never kill a shared terminal host, check child processes, take the GUI lock, log every launch.
license: MIT
---
# Shared computer job safety

Use before closing a window, killing or stopping a process, relaunching a job, launching an agent CLI or a heavy editor, taking the GUI, or creating anything that runs on its own on a computer the owner also uses. Commands are written as a Windows (PowerShell) example, each with a macOS/Linux equivalent. Past failure: closing one Windows Terminal killed two running project jobs, because the jobs ran as tabs inside it.

## Hard no's (no exceptions without the owner's explicit OK for that exact action)
1. **Never kill or close `WindowsTerminal.exe`, or agent processes such as `claude`, `codex` or `node`.** Launchers often run as tabs inside one terminal window. Closing the window kills every tab.
2. **Never kill a process you didn't start.** Only pids you recorded at launch. Idle apps the agent started itself may be closed; for anything else, list it for the owner first.
3. **No new scheduled tasks, startup entries, services, background loops or auto-running agent jobs without the owner's OK.** Only the standing jobs they approved stay.
4. **Never close** agent workstreams (a workstream is one stream of related tasks that one agent runs), app sessions you didn't start, the remote-control app, the password manager, shared hubs, or anything keeping the agent connected.
5. **Never read or print** credential files, key files, `.env`/auth/token files, or API keys. For "does it exist" questions, use only presence/size checks (Windows example: `Test-Path`, `.Length`; macOS/Linux: `test -e <path>`, `wc -c < <path>`).
6. **Use only the accounts (signed-in logins for an agent tool) on the project's official list.** Never sign in with an account the owner ruled out.
7. **Stop after 2 failed tries** on any one step. Report what broke, what's still fine, and the smallest fix. Then change the worker or the approach once.

## 1. Job registry (every launch)
Append one JSON line to a job log such as `<shared-folder>/jobs.jsonl` (create it if missing, UTF-8 no BOM):
`{"start":"<date time>","what":"<task>","tool":"<cli>","model":"<model>","account":"-","pid":1234,"host":"terminal tab","repo":"<repo>","log":"<log path>"}`
When it ends, add `{"end":...,"pid":...,"result":"DONE|PARTIAL|STOPPED"}`.
Close what you opened: every job ends by closing the browsers, servers and apps it started (by pid) and logging free RAM.

## 2. Before closing or killing anything
1. List the process tree (Windows example: `Get-CimInstance Win32_Process | Select ProcessId,ParentProcessId,Name,CommandLine`; macOS/Linux: `ps -eo pid,ppid,comm,args`), then walk the children of the target.
2. **Live** = it has any child that is an agent, runtime, build tool or editor process, OR its log file changed in the last 10 minutes. Live means DON'T touch it.
3. Only an idle shell tab (no such children, log quiet 10+ minutes) whose pid is in the registry may be stopped, and by pid only (Windows example: `Stop-Process -Id <pid>`; macOS/Linux: `kill <pid>`). Never by name, never `taskkill /im` (Windows) or `killall`/`pkill` (macOS/Linux).
4. If the owner asks to "close all these windows": list what each window is (live vs idle), close only the idle ones they pick, and leave the terminal itself open. When they're at the computer, telling them which tab to close is better than closing it yourself.

## 3. GUI actions
1. Take the GUI lock (Windows example: `pc-lock.ps1 take <name>`; macOS/Linux: a lock file made with `mkdir <lock-dir>` or `flock`, or your equivalent). BUSY: wait and retry a few times; if still busy, tell the owner once and move to non-GUI work. CONTROL_UNAVAILABLE: the owner is using the mouse; wait. Never wait forever: check the lock owner is alive, wait a short time, then report.
2. Do the one GUI step. Renew the lock every few minutes; it goes stale after 10.
3. Free the lock straight after, even if the step failed.
4. Heavy editors: open with `Start-Process` on the quoted file path (Windows example; macOS: `open`; Linux: `xdg-open`), record the pid, target that pid only, and close only that pid. One instance at a time unless RAM clearly allows two. Never run two heavy GPU apps together. One heavy GPU job at a time.

## 4. Before any launch
- Free RAM is 2.5 GB+ after the launch (more for heavy editors). Check with `Get-CimInstance Win32_OperatingSystem` FreePhysicalMemory (Windows example; macOS: `vm_stat` plus `sysctl hw.memsize`; Linux: `free -m`).
- Unset API key env vars at process scope for account-login runs, so the account is billed, not the API.
- Scratch goes outside project folders. Don't install onto the system drive without asking.
- The owner's own apps (for example their DAW, plugins and samples) keep working. Map paths before any move; leave a junction (Windows; a symlink on macOS/Linux) if something must move.

## 5. After a launch or relaunch
Agent CLIs run headless when the owner requires it, never interactive and never with remote-control flags. Within 2 minutes, confirm the log is advancing (size or mtime changed). Report one line: what, account/model, pid, ETA. If it isn't advancing after 2 checks, stop and report. Don't relaunch in a loop.

## 6. File writes
UTF-8 no BOM (Windows example: `[IO.File]::WriteAllText(path, text, (New-Object Text.UTF8Encoding $false))`; macOS/Linux: Python `open(path, "w", encoding="utf-8")`, which writes no BOM). Back up any config file you overwrite to a dated backup folder first. "Delete" means move to the backup folder unless the owner said hard delete.

## Self-check before the action
- [ ] Not the shared terminal host, and not a pid I didn't start.
- [ ] Process tree checked; target has no live children and its log is quiet.
- [ ] GUI lock taken (and will be freed).
- [ ] RAM checked; right account; API key unset for account runs.
- [ ] No scheduled task, startup entry or service created.
- [ ] No secret file read or printed.
- [ ] Launch is logged in the job registry and the log is confirmed advancing.
- [ ] At job end: closed what I opened (by pid) and logged free RAM.
- [ ] This isn't a third try at a failed step.
