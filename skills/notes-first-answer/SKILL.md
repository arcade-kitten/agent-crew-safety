---
name: notes-first-answer
description: Use before answering any question, giving advice, or starting a job. Search the project notes and the shared board first, then answer citing the notes.
license: MIT
---
# Notes first, then answer

The notes (an Obsidian notes folder or similar) are the second brain. Answering from memory alone repeats old work and misses decisions. Run this before every answer about the owner's projects, rules or decisions, and before every plan, research job, or brief. Small talk, one-word answers and quick fact checks are exempt.

## Steps
0. **Prior work first, then the graph, then the files.** Never read the whole notes library.
   - First check what's already done: existing audits, research reports, DONE files and the status file. If one covers the question, build on it and only research the delta.
   - Then use the link graph (a notes library search tool, a MOC/index note, meaning a map or index note that links to related notes, or backlinks) to find the few specific notes that matter.
   - Then read only those files. Reading folders end to end or skimming everything is a fail.
1. **Pick the notes library.**
   - Keep one notes library per area (for example music, life, games) plus a rules/status/skills folder.
   - Agents may add notes, organize and fix links freely, but don't rewrite the owner's own notes, and never upload any of it.
   - Prefer the fresh source of truth over older mirrors.
   - Respect any folders the owner marked off limits: do not open, write or sync them.
2. **Search it.**
   - Use a full-text + link-graph search over the notes libraries if one exists (search, read one note, list its links/backlinks).
   - If not, use `rg -i -l "<2-3 key words>" <notes library> | head -20`.
   - Open the top 2-5 notes and actually read them. Prefer the MOC/index, Decisions and Research notes.
3. **Check the board.** A shared board is not messaging; every agent reads it and posts START, DONE, BLOCKED and HANDOFF lines. Read the recent lines so you don't redo or contradict another agent's live work.
4. **Answer, building on what's there.** Don't redo past work, and say if the notes already decided this.
5. **Cite.** On replies that did work or answered a project, rule or decision question, add one short line at the end, `Notes: <note names>`. If nothing matched, write `Notes: no hit`. Keep the Notes, Prior work and Gates lines to one short line each.
6. **Write back.** When you find something new and durable (a decision, a research result, a fact), add or append a note in the right folder (Research or Decisions) with its sources and date. If you only have read access, list it for the owner.

## Harness jobs
Every brief and DONE report carries `NOTES-READ:` lines with real absolute paths that exist; fake or relative paths fail the proof check. It also carries a `NOTES-WRITE:` line for anything written back.

## Don't
- Don't skim titles and call it read.
- Don't crawl the whole notes library (or all transcripts) when an audit, research note or graph hit already points to the answer.
- Don't paste secrets from notes. Source code, secrets, private notes libraries and unreleased work never go to outside services.
- Don't block a quick yes/no on a long search. Spend 1-2 searches max on quick asks.
