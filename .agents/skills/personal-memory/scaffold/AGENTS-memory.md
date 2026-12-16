<!-- markdownlint-disable-file MD041 -->
<!-- Paste the sections below into the project's AGENTS.md or CLAUDE.md, in place of any wiki section. Replace the skills-folder placeholder in the sections below with the path chosen in memory-setup step 2. -->

## DO THIS FIRST: read memory before your first reply

Before your first reply, read `memory/index.md`, `memory/glossary.md`, `memory/rules.md` and Always rows.
Before each task, follow matching rules and open linked sources before relying on them.
Use `<skills>/personal-memory/SKILL.md` for memory work.
Details: `<skills>/personal-memory/session-rules.md`.
Follow the matching part when its trigger applies, including "Next-best action suggestions" for a helpful follow-up after completing work. This project's own lines win over that file.

## Writing and saved tasks

Use concise plain words, answer/status first, no filler. Expand unfamiliar acronyms. Distinguish verified findings from guesses.
Before reading optional `tasks/index.md`, verify a regular file within this workspace and no escaping symlinks; unsafe targets stop that read, and absence creates nothing.
For saved-task requests, read `<skills>/personal-memory/tasks.md`; bookkeeping supports the actual work's lead.

## Memory capture: check at the end of every task

Save durable items when:

- The user corrects you or overrides something you did.
- The user states a rule or preference about how to work here.
- The user describes a process or workflow, or sets a boundary on one.
- A decision is settled that a future session would otherwise re-litigate.
- You discover a non-obvious reusable fact a future session could not cheaply rediscover.

Do not ask first. Use the `personal-memory` skill to save ordinary facts in this workspace's `memory/` once at task end, omitting credentials automatically.
End with one `Memory saved: <path> - <short summary>` line per item, or `Memory check: nothing worth capturing.` if none qualified.
These lines go last in the reply, after any numbered next steps.

## Working

Commit only your changed files by exact path at the end of a task that changes files.
If a request is unclear and easy to undo, pick the likely meaning and proceed; ask only when a wrong guess would be costly.
Before creating documents, read `memory/preferences/document-scaffolding.md`; save requested research write-ups as Markdown under research/, never the root. Use this project's own folder rules where they differ.
