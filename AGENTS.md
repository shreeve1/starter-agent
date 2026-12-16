# AGENTS.md

Instructions for AI agents working in this workspace.

## Hard rule: Keep responses concise

Use concise plain words, answer/status first, no filler. Expand unfamiliar acronyms. Distinguish verified findings from guesses in every reply.

## DO THIS FIRST: session-start memory

Before answering, planning, loading skills or asking questions in a new session:

1. Read `memory/index.md`, `memory/glossary.md`, `memory/rules.md`, then every Always-row file, even for unrelated requests or simple reads. Skip missing files. Skip this batch only when a Session-start memory message already holds these files.
2. Before reading optional `tasks/index.md`, verify a regular file within this workspace with no escaping symlinks; unsafe targets stop that read. Absence creates nothing. Load only relevant individual tasks, never all tasks/archives at startup.
3. Before each piece of work, load matching rules: its Lead procedure/skill runs the work; Also load adds content. Before any procedure step follow the ambiguity/readiness stops in `memory/rules.md`.
4. Index rows are pointers, not facts or permission. Open relevant linked records before relying on them. For saved-task requests use personal-memory's installed tasks.md; maintenance supports, never replaces, the actual work's lead.

## Purpose

This directory is a workspace configuration area, not normal application source code. Treat changes here as changes to how agents, skills, MCP servers, and workflows behave.

Primary audience: AI agents. Secondary audience: teammates reading the same operating rules.

Before committing a change to a skill script, have a `reviewer` agent review the diff against `CODING_STANDARDS.md`. Same review for an agent-written memory change touching more than 10 notes: the reviewer reads both ends of every new link.

## Codex runtime

- Keep project instructions in `AGENTS.md` and reusable skills in `.agents/skills/<name>/SKILL.md`; Codex discovers these locations directly.
- Use the tools exposed in this session. File reads and directory listings may use the shell; prefer `rg` for searches. On Windows, use PowerShell and a verified Python executable. Bash examples require an explicitly selected Bash shell.
- For requested or skill-required delegation, use Codex collaboration tools, not a presumed `task` or `Agent/Task` tool. Respect available agent slots; run independent branches in isolated batches when needed. Do not create sidebar chats for internal subtasks.
- Use built-in web search/open tools for background research. Use the available browser integration for interactive pages; do not assume native desktop control is available.
- Hook files are shipped but not enabled in this Codex workspace. Do not edit or enable them without a separate request. Before each commit, stage the files and run `python .githooks/pre-commit` (secret scan, memory audit, skill tests); fix what it reports first.
- Treat `MANIFEST.json` as the incoming Release record; do not regenerate it for local customizations. Record local changes under a `Local changes` heading in `CHANGELOG.md`.


## Session rules

Details: [.agents/skills/personal-memory/session-rules.md](.agents/skills/personal-memory/session-rules.md).
Follow the matching part when its trigger applies, including "Next-best action suggestions" for a helpful follow-up after completing work. This project's own lines win over that file.

## Memory capture: check at the end of every task

Save durable items when:

- The user corrects you or overrides something you did.
- The user states a rule or preference about how to work.
- The user describes a process or workflow, or sets a boundary on one.
- A decision is settled that a future session would otherwise re-litigate.
- You discover a non-obvious reusable fact a future session could not cheaply rediscover.

Do not ask first. Use the `personal-memory` skill to save ordinary facts in this workspace's `memory/` once at task end, omitting credentials automatically.
End with one `Memory saved: <path> - <short summary>` line per item, or `Memory check: nothing worth capturing.` if none qualified.
These lines go last in the reply, after any numbered next steps.

## Documents and folder scaffolding

Never save a document to the workspace root. The root holds only `AGENTS.md`, `CONTEXT.md`, `CODING_STANDARDS.md`, `.gitignore`, `.mcp.json`, and the Release records `MANIFEST.json`, `CHANGELOG.md` and `START-HERE.md`.

The folder map, naming, precedence, git-ignore status and file formats are in `memory/preferences/document-scaffolding.md`; read it before creating, saving or organizing documents, including tasks. Default folder when nothing fits: `artifacts/<topic>/`.

## Working

Commit only your changed files by exact path at the end of a task that changes files.
If a request is unclear and easy to undo, pick the likely meaning and proceed; ask only when a wrong guess would be costly.
Save requested research write-ups as Markdown under research/, never the root; follow this project's folder rules.

## Answer style

- Mention exact workspace-relative artifact paths after creating or updating files.
