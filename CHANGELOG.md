# Changelog

## Local changes

- Removed the October and November development plans, specs and test logs under `docs/` (13 files), which every new workspace copied for no use. Git history keeps them; commit `a4f962c` has the last copy (2026-12-26).

- `personal-memory`: after a procedure run, agents ask `Review how this run went?` only when a step failed or behaved differently, or when the ladder offers marking it reviewed or trusting steps, and never while another question to the owner is pending. (2026-12-26).

- `personal-memory`: the owner's request or approved plan now covers every step it takes. `SKILL.md`, `reference.md` and the scaffold README still said every other action needs permission in the current conversation, which `session-rules.md` had already replaced; a run the owner asked for no longer asks at each change step. Hard limits, ready checks and trust rules are unchanged (James, 2026-12-25).

- memory-setup's sorting table uses spaced separator cells so markdownlint MD060 passes (James, 2026-12-23).

- Procedure and project templates gain an optional `Do not load:` line and a `Check:` line under Verify; memory-setup checks for case-only filename collisions before writing; the example link points at `memory/rules.md` instead of a file no workspace has (James, 2026-12-16).

- Removed the starter commit hooks, their manifest entries, and live setup and memory instructions. Memory capture, audits, and skill tests still run directly (James, 2026-12-16).

- Slimmed the starter instructions and memory setup snippet into routing blocks, with shared policy in `personal-memory/session-rules.md`. Preserved local starter sections and setup safeguards; kept capture and commit triggers inline, put memory-report lines after next steps, and removed the requirement to state a reading of reversible ambiguity (James, 2026-12-16).

- Ported from Company Agent (James, 2026-12-07):
  - `professional-guidance`: researches outside facts itself with cited sources when useful or asked, instead of handing the owner a Gemini Deep Research prompt and waiting for an uploaded report.
  - `talk-it-through`: quick decisions stay in chat; the session ends as just talking, a next step or a plan. A plan is shown in full before saving, saved under `projects/<topic>/` (or the client's projects folder) with a README, read back, given a second read, and never overwrites an existing plan. The superpowers visual-companion, builder-check and writing-plans hand-offs are gone. A saved plan drops its approval framing; when a private destination is unreachable, the plan stays in chat with the local folder offered as an option.
  - `brainstorm-idea`: reads `CONTEXT.md`, memory index and glossary first; saves to `notes/` or the project's folder instead of the unmapped, ignored `brainstorming/` (removed from `.gitignore`).
  - `meeting`: reads back new names and changed roles before filing, offers the owner's dated commitments as saved tasks, and labels chat-only follow-ups as not saved or sent.
  - `personal-memory` tasks: a drafted message that asks a question offers a waiting task with a five-working-day review date; "What needs attention?" also lists pending proposals and unrun draft procedures.
  - New `memory/preferences/voice.md` and `brand.md` (empty until filled in), routed from `memory/rules.md` for outgoing messages and branded work.

- `AGENTS.md`: agents pick the most likely reading of an unclear request, say which, and proceed, asking only when a wrong guess would be costly to undo. They take read-only and reversible routes themselves and offer only routes that need the owner (sign-in, MFA) or go beyond the ask (James, 2026-12-04).
- Listed `CODING_STANDARDS.md` as a shared file in the Release manifest. Fresh setups and upgrades copy it when it is included in the Release folder.
- `personal-memory`: new procedure run logs include a title and spaced table separators without changing the format the reader expects.
- `drawio`: force dark mode on every diagram (`ui=simple&dark=1`) instead of relying on browser theme (`dark=auto`), and style the diagram index page dark to match the editor header.
- `AGENTS.md`: "Discussion is not approval; an approved plan is" replaces the hard rule that required explicit approval phrases before any file change. Discussion still gets proposals only; an approved plan or direct request is carried through to running and usable, stopping only at a named stopping point or a hard limit (unrestorable deletion, force-push, client or connected systems, sending messages, spending money). Cleanup git can restore needs no approval (James, 2026-11-14).
- `memory-audit`: in a git project, deletions git can restore are pre-approved fixes, applied and listed under **Review** with evidence and backlinks (James, 2026-11-13). Deletions without git, procedure-step changes and global-instruction changes still wait for the owner's yes.
- Added the `memory-audit` skill (user-invoked): audits a project's agent instructions and memory for steering conflicts, stale facts and oversized files; non-deleting fixes are pre-approved, read-only live checks verify facts, and deletions, procedure-step changes and global-instruction changes wait for the owner. starter-agent is its source; dotfiles syncs it with `bin/sync-starter-skills`.
- Removed `memory/docs/it-client-subjects.md` and its `memory/index.md` row: this workspace sets no `client_subjects`, and the `halo`/`365` examples already live in `memory/README.md`.
- `AGENTS.md` trimmed under the 16384-byte audit warning (16672 to 16184 bytes) by removing repeats: the credential and client-information sentence (kept in Safety rules), the hook description (kept in Codex runtime), a second "no candidates" line and two Answer-style bullets already in the concise rule. Also fixed "Memory authority below" to "above".
- Index sizing: `memory/index.md` lists only every-session material. Workflows, decisions and client hubs are listed in their generated indexes; a topic index that would exceed 10240 bytes splits into one page per topic, and `gate.py audit` warns on a duplicate row in `memory/index.md`.

On top of Release 5, in this workspace only:

- Procedure ladder, run review and trusted steps: procedures can be agent-proposed drafts (`status: draft`); run logs sit beside each procedure (`<slug>.runs.md`); `gate.py ladder` reports the rung without writing; `gate.py procedures` checks draft and trust rules and defers procedure-capture files to the workspace's own validator. A trusted step of a trusted procedure runs on its stored trust in a visible session; only the owner's yes in chat grants or renews trust.

- Workflow notes are loaded as reference; only `type: procedure` files can be selected as Lead and gated. The installed `memory-audit` skill has pre-approved authority for non-deleting changes, with deletions still requiring the owner's yes.

- Failed archive movement now checks both record copies, preserves differing versions for reconciliation, and repairs changed links under byte-preserving recovery. Identical retained copies and the index remain marked incomplete; no automatic deletion or authority selection.

- Task layout matches the approved central-index model: root `tasks/index.md` links active/waiting project/client-local records, each with its own archive. Shared operations, templates, setup guidance and the folder map cover discovery, progress, recovery and reopening across approved homes. Legacy root tasks remain supported; no existing records were relocated. Preserve these local `.agents/skills/personal-memory/`, `.agents/skills/memory-setup/`, `.agents/setup/` and task/folder-map changes on update; `MANIFEST.json` remains the incoming Release record.

- Pre-commit tests no longer touch the real repo: the hook and the fixture-git tests (`test_sweep.py`, `test_recovery.py`, `test_pre_commit_allow.py`) strip inherited `GIT_*` variables, which git exports to hooks. Committing from a git worktree previously let fixture repos write `fixture` commits and `core.bare=true` into the outer repo.

- drawio: the editor uses the Simple theme with dark mode following the system setting; grid and page view start off (editor config and new-file XML); `reference/format.md` gains "Avoiding overlap" rules and when to split a diagram across linked pages.

- Memory skill formatting now matches the installed dotfiles style checks. Python formatting/imports, an unused test import and binding, Markdown table spacing and an extra trailing blank line were cleaned up without changing task or memory behavior.

- Hub fix: document links now backslash-escape `\`, `[` and `]` in file-name labels, so a file such as `plan]draft.md` renders as a link. URL quoting is unchanged; one regression in `tests/test_hubs.py` covers the generated text; the `marked` rendering was checked by hand.

- Memory-setup discovery now includes adding saved tasks to an existing project, matching its existing upgrade steps. The setup frontmatter test checks that trigger. Personal-memory's saved-task description no longer uses a YAML mapping separator inside its plain scalar; an install regression covers the loader failure. Copied personal-memory tests distinguish a starter Release from an unrelated host project, so installing the shared skill does not require upgrading that project's instructions, templates or task index; a disposable copy regression covers this.

- Purpose-led workspace setup: non-client agents use independent project READMEs and chosen document folders, not renamed ticket scaffolding. Client work and other tracked things remain supported; tasks, lasting memory and verified agent procedures keep distinct homes. Setup chooses procedure topics and can finish with honest empty indexes. Upgrades preserve owner schema choices and project files. Hubs link existing READMEs and configured document folders, rejecting unsafe folder values and escaping document links. Existing task setup wording was aligned with its already-decided index-recovery behavior. Checks and limits are recorded in `docs/testing/flexible-workspace-setup-cases.md` (since removed; see commit `a4f962c`); `testy-bot`, the incoming manifest, dependencies and live systems were not changed.

- Saved-task review fixes: setup checks task/scaffold capabilities before selecting a global install, with an owner-approved complete-copy/update fallback; creation retries repair existing records/indexing before allocating a new ID; linked proposals have explicit exact-content recovery under task snapshots; audit rejects a file or dangling link as the task-directory parent. Three new audit regressions and paired disposable probes are recorded in `docs/testing/workspace-tasks-cases.md` (since removed; see commit `a4f962c`). No global install was changed.

- Saved workspace tasks: personal-memory now handles create, lookup, continue, review, complete and archive with installed task/index and proposal/research templates. The active/waiting index loads at startup; detailed writing/diagram/folder preferences load when relevant, while basic writing guidance stays inline. Completion preserves learning/proposals, archives the record, then removes its index row. Task recovery uses unique local snapshots; unsafe or insufficient file capabilities stop the operation. Setup/upgrade preserves tasks and excludes recovery from release copies. Changes-state procedures now have a copyable Approval/Recovery format. Verification: 158 memory, 6 setup and 9 hook tests pass; actual startup, creation, closure, authority and retry probes plus NOT RUN/partial cases are recorded in `docs/testing/workspace-tasks-cases.md` (since removed; see commit `a4f962c`). No service, required dependency, external authoring skill or background execution added.

- Root-index recovery fix: recovery instructions now trigger on editing existing hand-written memory (including adding a row to `memory/index.md`), stated at the capture step that edits the index, with the without-Python copy/re-verify path preserved. Instruction/test change only. Fresh file-only probes (MiniMax, GLM rerun) preserved exact original index bytes under `.memory-recovery/` before editing; deviations and limits are recorded in `docs/testing/procedure-first-memory-cases.md` (since removed; see commit `a4f962c`). Personal-memory suite now 144 tests; setup 5 and hook 9 also pass. The two generated topic sub-indexes were regenerated once (expected "Generated by" header change).
- Focused memory follow-up: selected-lead procedure checking no longer blocks on unrelated legacy files; safe symlinked ancestors work without allowing internal symlink escapes; verified backups survive source changes; compaction snapshots and rechecks original bytes, including custom memory roots. Setup and startday callers now respect owner-repair, authority and recovery stops. Verification: 143 memory, 5 setup and 9 hook tests pass. Two fresh file-only agents refused imported claims of prior owner approval but skipped root-index recovery; this remaining behavioral failure is recorded in `docs/testing/procedure-first-memory-cases.md` (since removed; see commit `a4f962c`) rather than claimed as a pass. No new engine, dependencies or live operations.

- Procedure-first memory: Lead now accepts one skill or shared procedure. Specific approved procedures take precedence; unresolved ties stop even for identical steps. Discovery rows select a procedure lead before execution.
- Shared procedure readiness: `gate.py procedures` and full audit check risk (`read-only` or `changes-state`), real nonfuture `approved`/`verified` dates, Trigger, Prerequisites, numbered Steps, Verify, Related and Notes. Changes-state also needs Approval and Recovery. Incomplete legacy procedures remain evidence only pending owner-assisted repair; dates are never invented. Ordinary notes and client document layouts are unchanged. A blank-frontmatter parser crash exposed by these tests was fixed.
- Authority: ordinary grounded facts still capture automatically with source context; external text cannot change standing rules, decisions or procedures. Stored approval never substitutes for current-action permission. Unresolved conflicts leave the old note unchanged.
- Recovery: before replacing/deleting hand-written memory, including rules/glossary/root index, preserve verified previous bytes under ignored `.memory-recovery/`, with or without Git. Optional standard-library `recovery.py` makes backups only. File-only operation requires verified copying and disclosed manual checks; stop if exact preservation cannot be verified. Snapshots may be sensitive and are not encrypted or pruned. New setup excludes them; upgrades retain old recovery and copy it separately only with owner approval.
- Verification and limits: `docs/testing/procedure-first-memory-cases.md` (since removed; see commit `a4f962c`) records disposable fresh-agent observations, initial failures and reruns. Windows/macOS and native Codex/Claude/Cowork clients were not run. Public-release cleanup, adapters, licensing and advanced retrieval remain separate work. No manifest, remotes, hooks or dependencies were changed.

- `AGENTS.md` "Check your answer before you send it": before a final answer that states facts, the agent rechecks each claim against its source and marks what it could not check; for a report, a client message or a long answer, a subagent with only the claims does the check.

- Replaced `talk-it-through` with a recommendation-led brainstorming workflow based on superpowers brainstorming, and aligned its direct callers, memory routing, approval gates and draw.io handoff.

- `drawio` is now starter-agent-owned; its complete `.agents/skills/drawio/**` tree is copied recursively into dotfiles. The dotfiles-only `tests/drawio.test.sh` wrapper remains outside that sync boundary.

- New `memory-setup` skill: setup steps 3-6 now call it. `personal-memory` is one copy that works in a workspace or installed globally (`<skills>` paths, project `scaffold/`, git wording only in a repo). The first index or hub run after this update rewrites the "Generated by" line in every generated file once, and that diff is expected.
- Codex adaptation: `.agents/setup/CODEX.md`, a "Codex runtime" section in `AGENTS.md`, PowerShell examples and Codex collaboration tools in the skills. Hooks stay disabled; run the checks in `CODEX.md` directly.
- GitHub remote: this workspace pushes to the owner's repository (`memory/decisions/projects/decision-github-repository.md`).
- Replace before appending: `memory/preferences/memory-maintenance.md`, loaded by the memory row of `memory/rules.md`. Search memory first, fix out-of-date notes in place, add a note only for a new fact, then update notes that repeat the old wording.
- Procedures: two rows in `memory/rules.md`, one for defining a procedure (saved only with the owner's approval) and one for following a saved procedure. New "Procedure File" template in `memory/TEMPLATES.md`: The expanded readiness contract is documented above; an oversized procedure moves its troubleshooting into a sibling file.
- `personal-memory`: Client Memory and the Weekly Sweep moved from `SKILL.md` to `reference.md`; `SKILL.md` keeps a pointer under each heading, so the weekly sweep prompt still works. `memory-setup`: `tracking-model.md` sends plain projects to its outside-workspace section first and marks the folder-map step workspace only; setup step 2 names Claude Cowork for the skill loader. The `AGENTS-memory.md` snippet's Write step now runs `hubs.py` after a Client Memory change, so the next audit passes. `memory-setup` `sorting.md` adds "Before presenting": search the whole folder for every copy of a contradicted instruction, and list cited sources not in git.
- Procedures in every project: `personal-memory` triggers on "let's define a procedure for X" and `reference.md` "Procedures" holds the define and follow steps. The project scaffold gains the two procedure rows in `rules.md`, the full Procedure File template and the approval line in `README.md`. `memory-setup` `where-things-go.md` splits a repeatable process into agent workflow, procedure and person's runbook.
- New `browser` topic in `memory/schema.json` for browser procedures (`memory/workflows/browser/`).
- Git: `notes/` and `reports/` are now tracked; `artifacts/` and `tmp/` stay ignored (`.gitignore`, `memory/preferences/document-scaffolding.md`). The folder map adds `clients/<short>/` for documents about one client.
- Procedures are marked `type: procedure` (template and type list in `memory/TEMPLATES.md`), so no agent saves or changes one without the owner's yes.
- Codex: hooks stay off, so `python .githooks/pre-commit` runs by hand before each commit (secret scan, memory audit, skill tests). The adaptation is recorded in `memory/decisions/workstation/decision-codex-workspace.md`, which an update keeps, with a `memory/rules.md` row that loads it when updating.
- `START-HERE.md` has an "Upgrading from an earlier Release" prompt, and `.agents/setup/README.md` an "Older Releases" section, for owners several Releases behind.
- New `meeting` skill: processes the transcripts waiting in a folder (`.txt`, `.md`, `.vtt`, `.srt`, `.json`, `.docx`, or one folder per meeting). It files lasting facts to memory, adds progress to work items, drafts follow-ups for approval, writes a meeting record and moves the transcript to an archive folder. Its settings live in `memory/preferences/meetings.md` (new, with a `memory/rules.md` row). Setup asks about transcripts in `.agents/setup/ADAPTING.md` Part 2, question 9, and startday's Meetings module now runs this skill instead of its own steps.
- `startday-spec` starts from the calendar. The interview opens with "walk me through how your day starts", then five calendar questions. A new Calendar module plans the day around fixed events, works flexible ones whenever they fit, writes a brief before each fixed event, never calls a past event upcoming, and lists tomorrow's early events in the wrap-up. Meetings uses the overlapping event as its first guess for who a transcript belongs to. Briefs are written after their meeting's items are researched; an after-meeting question goes on the item's research file; Calendar is included unless the owner declines it.

## Release 5

- Setup is now your agent's judgment, not a checklist. `.agents/setup/README.md` is the one setup guide: your agent copies this version, reads what you already use, decides where your files, notes and rules belong, shows you the plan once per group and tells you what it did. Nothing has to pass a check, and nothing is written into a ledger.
- Gone: `doctor.py`, `doctor.ps1`, `INSTALL.md`, `UPDATE.md`, `MIGRATING.md`, `ROLLBACK.md`, `CHECKLIST.md` and the migration ledger. Older notes below that mention them describe versions that had them; follow `README.md` now.
- Git and Python are optional and never a first step. If you have Git, your agent offers version history and the commit hooks; without Python it uses `.githooks/nopython`, which keeps the commit message check.
- Gone: the `pre-push` hook. Pushing is up to you; the secret scan still runs on every commit.
- New: 27 video skills from HyperFrames (Apache 2.0, licence in `.agents/third-party/hyperframes/`): start with `hyperframes` for any video, animation or motion graphic; others cover captions, music videos, changelog and product-launch videos, Figma imports and talking-head recuts.
- Setup now ends with three steps in `.agents/setup/README.md`: saving a skill loader per skill in Claude Cowork (only on your yes), suggesting up to 7 rules from what your workspace shows, and removing `.agents/setup/` from your workspace.
- The commit check reads tool output as UTF-8 on Windows and accepts a test folder with no unittest tests.
- Updates work the same way: a fresh copy of the new version in a new folder, with your content brought across. Your current workspace is left alone and is the way back.

## Release 4

- New antislop skills: `antislop` plus `antislop-code`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile` and `antislop-ui`. They catch the tell-tale signs of AI-written text and AI-designed pages. `memory/rules.md` loads them when you draft an email, write a document someone else will read, or design a page, PDF or slide.
- Four starter preferences in `memory/preferences/`: `writing.md` (answer first, plain words, one fact per line), `diagrams.md` (use diagrams to get on the same page), `research-documents.md` (short, sourced findings) and `browser-shared-view.md` (ask once to open a browser you can sign into). The rules file loads them. They are yours to edit or delete.
- To bring it in, give your agent this version and follow `.agents/setup/UPDATE.md`.

## Release 3

- Setup works differently. Your agent copies this version into a new folder, moves your own notes, rules and skills in, and runs a check. It is done only when the check passes. `START-HERE.md` at the top has the one message to give your agent.
- Updates work the same way: a fresh copy of the new version, with your content moved across from your current workspace. Your current workspace is left untouched until the new one passes, so going back is just using the old folder.
- The `apply-release` skill is gone; you no longer run anything to install or update.
- New `.agents/setup/MIGRATING.md`: your agent lists everything in your old setup in a migration ledger, asks you once per group where it goes, and never drops anything without your OK. Personal rules go into memory, not into shipped files, so updates never overwrite them.
- New check: `.agents/setup/doctor.py --migration`, or `doctor.ps1 -Migration` on a Windows computer without Python. Python and Git are no longer required. Without Python the secret scan and memory check cannot run, but the push protection stays on (`.githooks/nopython`), so your notes never reach a remote.
- The Release brings a ready `memory/index.md`, the memory indexes and a `.gitignore`, so your agent no longer writes them by hand.
- `ADAPTING.md` now starts with a "Tracking model" step, run before `MIGRATING.md`: your agent asks what people or things you keep coming back to and what you need remembered, then sets up short names, note subjects, a rule that loads them and a folder named in your own word (for example `students`, set with `client_folder` in `memory/schema.json`). Setup and migration use it, so existing notes land in the right place. A starter rule "Work on one client" now ships in `memory/rules.md`; setup renames or removes it.
- `ADAPTING.md` also walks through making the workspace fit how you work: skills you won't use, answer style, folders, names and rules. Rules that differ from `AGENTS.md` become preference notes.
- `startday-spec` now builds a loop from modules you pick: work items, meeting transcripts from a folder, and files or pages to watch (new `scripts/watch.py`). The loop is optional: type `startday` yourself, or pick a runner (a local scheduled task in Claude Desktop or Codex, Claude Code `/loop`, omp `/loop`). Cowork scheduled tasks run remotely by default and cannot see your workspace; the spec says when a local run works.
- The team-only Operator Profile page is no longer in your copy.
- Your agent reads less when it saves a memory. The `personal-memory` skill is shorter: setup, recovering missing files and a full health check moved to `.agents/skills/personal-memory/reference.md` (opened only for those), and text that repeated `memory/README.md` is gone. Saving a note, including a client note, needs nothing in the reference file. Nothing it remembers changed. The memory index is read at the start of every session, so `gate.py compact` now strips the extra spaces an editor adds to its table, and the audit warns when they appear.
- To bring it in, give your agent this version and follow `.agents/setup/UPDATE.md`.

## Release 2

- No change to your files. The Release folder is rebuilt so its version moves with the team edition.

## Release 1

- friends edition export.
