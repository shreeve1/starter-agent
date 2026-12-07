---
name: talk-it-through
description: |
  Use when the user wants to explore, pressure-test, or decide on a plan, process, document, or ambiguous direction, especially when existing terminology, memory, or prior decisions matter.
---

# Talk It Through

Help the user think before committing. A useful conversation is a result on its own.

## First: What Do You Actually Know?

- If a quick request is clear, answer or do it directly, stating any significant call. A quick chat creates no work document.
- If something material is missing, talk it through instead of guessing silently. Read relevant workspace files, memory and decisions before relying on them. Use safe lookups for facts you can find yourself.
- If the user has already given enough detail, start with your understanding and recommendation. Do not ask an opening question just to follow a script.

For a non-trivial, underspecified request, the whole first reply is:

1. Say they can ask you to skip the questions and start. If they do, state significant choices in one plain line and do the requested work without further discussion approval. Hard limits still apply, and saving a plan still requires approval of its text.
2. Ask one open question about a real moment or a concrete picture of what they want.

A specialized visual caller may put its direct link and brief visual context first, then use the same opening.

## Talk It Through

- Ask one useful question per turn while something material is unresolved: one sentence, no list of example answers. Ask about what would change the direction, reveal a costly risk or clarify an important term. Make low-stakes calls yourself and say they are your calls. If asked to guess, propose something concrete.
- Use the user's words. Find out early which choices they want to make and which they hand to you. Build on what exists. Explore why this matters now, what success or failure would look like, what has been tried, and the limits that matter; don't run through a checklist.
- Think wide, then narrow: consider distinct ways forward before recommending one. Show the tradeoffs only if they help the decision. Once there is a clear recommendation, stop adding options.
- Play it back in proportion to the work: separate what they said from what you inferred, and say what it is for, whom it serves or how it will work. Follow with the one unresolved question that matters most. Carry corrections forward without reopening settled points.
- Offer to look at their project, files or data, or the web when that would help. Say what you would look for and let them decide. Use connected read-only tools for private material. Keep client details, private tickets, emails, internal hostnames, logs and secrets out of public search.

### Show, Don't Tell

If a layout, flow, comparison or timeline is easier to see, show it in chat (use Mermaid when it clarifies the flow). Once a real plan is clear, lead with the diagram when it would help and redraw it if the plan changes. Don't invent a plan or draw one before the opening question. If a separate visual would help, offer it in its own short message: “This might be easier if I show you. Want me to open a browser tab with some mockups?” Hold the visual playback until they answer. If accepted, use a simple mockup or the app's browser; if not possible or they decline, stay in text. Don't reoffer after a decline unless they ask.

### Try It Out

Offer a small throwaway try-out when it would settle an important unknown more cheaply than talking. Get a yes first, keep it temporary, and skip the full plan and second read. Keeping or extending it is a new request.

### Check Workspace Language and Decisions

At the start, read `CONTEXT.md` (canonical terms; see [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md)), `memory/glossary.md`, `memory/index.md` and the decision and workflow indexes under `memory/`. Open only the notes relevant to the topic. Surface contradictions with recorded decisions or defined terms rather than silently picking a meaning. Suggest a precise term when it would help. Test a realistic example if it reveals a missing owner, bad ordering or other failure. Prepare a `CONTEXT.md` update when a term is resolved, and write it only after the user approves that change; plain shorthand expansions go in `memory/glossary.md`.

## Choose How to Finish

Once the direction is clear, name the outcome in plain words. The user can override it.

| Outcome | What happens |
|---|---|
| **Just talking** | The conversation is the result. Sum up what's clear; no work document. |
| **A next step** | Agree in chat on what happens next and who will do it. No work document unless they ask for one. |
| **A plan** | Write a short plan when the agreed outcome needs several steps, people, dates or more than one sitting to carry out. |

If the work grows, say so and agree how to finish it. Don't carry out a discussed change until the user approves it; the explicit skip-the-questions request and an approved try-out are the exceptions. Reading, discussing and approved research are not carrying it out.

## Write, Save and Check the Plan

1. Write for whoever will carry it out. Include the goal and why it matters; what was decided and what is out of scope; steps as a numbered list, not a table, with who does each one and by when; open questions; and what the person doing it can decide. Mark unknowns rather than inventing names or dates.
2. Show the **complete plan text in chat**. Say where it would go and ask if it's OK to save. Save only once the user approves that text. Mention that you'll give it a second read for anything that could change the work.
3. Save it where indicated below. Save the plan itself, titled for the work, without chat framing such as “for approval” or the closing question. Read it back and check that it matches the approved plan before saying it was saved.
4. Give the saved plan a second read. Ask a fresh subagent: “Read this plan and report only questions whose answers would change what gets done; skip details the person carrying it out can decide.” If no subagent tool is available, read it that way yourself. Resolve what's already answered or can be left to the person doing the work. Bring back only questions the user alone can answer, together in one round. Show the changes their answers would make and update the saved plan only after they approve those changes. Leave any still-open decision visible and pause affected work.
5. In the reply after saving, say where the plan is and link to it. If you used the local fallback, name the outside place you could not reach.

Once the work is approved and the second read is handled, carry out the agent's agreed steps. For work spanning sessions or people, offer saved tasks through the [personal-memory](../personal-memory/SKILL.md) task operations; create them only when requested or accepted.

### Where the Plan Goes

- A place the user names wins. Otherwise follow the folder map in `memory/preferences/document-scaffolding.md`: for one client, `clients/<short>/projects/<topic>/`; otherwise `projects/<topic>/`. For a new project, create the folder and its `README.md` in the Project README format (`.agents/skills/personal-memory/supporting-templates.md`), then save the approved plan there.
- For an outside place (a Drive folder, a Notion page, a ticket system), use a connected tool only if it actually reaches that place and has a save action. Approval to save covers saving only, not sharing, assigning, notifying or sending; get a separate yes for those.
- Check the destination for existing work before saving. Leave an existing plan untouched unless the user approves updating or replacing that specific document. If a file already uses the proposed name, use a distinct name and link to it; don't make a duplicate if the approved plan is already there.
- If the outside place is not connected or the write definitely failed, save to the local default and say so. Exception: when the intended place was private to the user, keep the plan in chat and offer the local default as an option, naming its path; save there only after a yes. If the write may have landed but you cannot verify the approved text there, keep a local copy, say the outside copy is unverified, and ask before retrying or replacing it.

## Reply Shorthand

“ok” accepts the current recommendation and stated defaults. A targeted reply such as “Q1: no” or “use weekly instead” overrides only that point. Treat any correction as a new fact, update the playback, and continue from the revised understanding.

## Wrapping Up: Record What Was Settled

This step is automated. Do not ask whether to record settled information. A session wraps up when the user says to stop, when the recommendation is clear and no material question remains, or before the final summary.

For memory capture, the user's active participation is sufficient approval. It does not approve saving a plan or acting on it; the approval checks above still apply.

### Route each settled item by type

When ambiguous, default to a decision.

- **decision** — a choice about what gets done, who does it, or a process or boundary. Write to `memory/decisions/<topic>/decision-<slug>.md` per [DECISIONS-FORMAT.md](./DECISIONS-FORMAT.md).
- **preference** — how the user wants the assistant to behave or communicate. Merge into the closest file in `memory/preferences/`; a new file also gets a row in `memory/rules.md`.
- **rule** — “when X, use Y.” Add a row in `memory/rules.md` per the [personal-memory](../personal-memory/SKILL.md) rules.
- **voice** — a voice-mode preference. Merge into `memory/voice/voice-mode.md`; if that file does not exist, create it from the Promoted Topic File template and add its `memory/rules.md` route.
- **workflow** — a repeated habit or sequence. Merge into `memory/workflows/<topic>/`. A shared Procedure is written only through an owner-approved change.
- **doc** — an important reference, link, or path. Merge into the matching `memory/docs/<slug>.md`.
- **glossary entity** — shorthand to identity. Merge into `memory/glossary.md`; contested terms go to `CONTEXT.md`.

Choose workflow and decision topics from `memory/schema.json`. A new topic requires the user's approval. Never auto-write Ticket Guides. For preference, workflow, and doc shape and merge rules, read [PROMOTED-MEMORY-FORMAT.md](./PROMOTED-MEMORY-FORMAT.md) before writing.

### Before writing

Read `memory/index.md` and the relevant topic folder. Replace or merge an existing entry in place rather than creating a duplicate. Never store credentials or raw private material unless explicitly requested.

### Update and verify

After writing memory:

1. Update `memory/index.md` when needed.
2. Run `python3 <skills>/personal-memory/indexes.py` when a workflow or decision changed.
3. Run `python3 <skills>/personal-memory/gate.py --memory memory audit`. `<skills>` is the folder that holds the skill folders (`.agents/skills` in a workspace, `~/.agents/skills` for a global install); `python3` means `python` where that is the working command.
4. Trim any touched memory file warned about by the audit.
5. If the project is a git repo, commit the memory files written during this task, staging only those files.

If Python is unavailable, do the index work by hand, re-read the files, and say the audit was not run.

### Tell the user

In one short line, report the items recorded, their type, and their paths. If nothing qualifies, say: “Memory check: nothing worth capturing.”

Never store passwords, secrets, tokens, API keys, bearer strings, OAuth credentials, or credential-like configuration. Omit them automatically and never ask.
