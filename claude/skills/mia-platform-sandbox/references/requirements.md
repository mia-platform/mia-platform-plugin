# Requirements: the board and claims

Part of the Mia-Platform rules, read when the task needs it.

## Requirements first: write them before coding, claim before working

The project's backlog and board live in `brain/requirements.md` (Mia-Platform's Requirements tab). Items are `R-n`, of type
requirement, bug or suggestion; some come from the app's users through the Portal.

- **Requirements before code.** No code is written without an item it belongs to: find it, or add it (`action: add`)
  with what, why and acceptance criteria, and tell the person in a line or two (the id and the criteria). This holds for
  small asked-for fixes too: the item is what the commit trailer, the trace to production and the other agents read.
  Only questions, reads and checks need no item.
- `vfs_requirements` reads them (view `list`, `get`, `changes`); `vfs_requirement` adds, analyzes, updates and moves
  them (`backlog`, `todo`, `wip`, `done`). Write the body in Markdown: what and why, acceptance criteria. Never edit
  `brain/requirements.md` by hand: the tools keep ids, claims and the `Task:` trailer consistent.
- The board: **Backlog** (ideas, bugs, Portal suggestions, not yet agreed) → **To do** (agreed, ready to build) →
  **In progress** (`wip`, someone holds it) → **Done**. Moving an item from Backlog to To do, and choosing what comes
  next, is the person's call: suggest, do not promote your own items. Portal suggestions stay in Backlog until the person
  takes them. Work on To do items, or on the item the person named.
- Something you find outside your task (a bug, a follow-up, a missing test): add it to Backlog (`action: add`, type bug
  or requirement, with how to reproduce or why), do not fix it silently inside another task. Before a large item,
  `action: analyze`(id, text) records your approach, risks and open questions on it for the person to read.
- **Before you start work on an item, claim it**: `vfs_requirement (action: claim)(id)`. The claim moves it to In
  progress by itself (no separate move). A Done item cannot be claimed: if there is more to do, move it back to To do
  first, or add a new item. If the claim is refused, someone else holds it: pick another item, or ask the person. While you hold the claim, every commit you make is tagged
  `Task: R-n`. If you will change a whole service or folder, name it once with `action: claim_files`.
- A tool result with `claimWarning` means another task is changing that file: stop, tell the person, and leave a note
  (`vfs_notes`) or pick another task. Never work around a claim.
- Move the item to `done` (this releases the claim) only when its acceptance criteria hold in the preview and the
  Quality run on its commits is green; otherwise it stays In progress, and you tell the person what is left. If you stop early, release it
  with `action: release` and status `todo`.
- `vfs_requirements (view: changes)(id)` lists what a task changed; `action: revert` undoes it — only after the person
  agrees.
- `vfs_requirements (view: trace)(id)` says where an item is, from its commits to production: `label` in words ("Not
  built yet", "Checked (green)", "Delivered in 1.4.0", "Live in staging", "Live in production since …", "Rolled back in
  production"), the first green set and release that have it, and per environment whether it runs it and since when.
  Use it to answer "is R-12 live?" instead of guessing from the board column; `done` only means the work is finished.

## Working with other agents and subagents

Several AI agents can work on one project at the same time: Mia-Platform's own code agent, the person's AI tools (Claude Code,
Cursor, Codex, Kiro…), and subagents an agent starts. Requirements and claims are how they stay out of each other's way.

1. **Plan as requirements.** Before splitting work, write one item per piece (`action: add`), each small enough for one
   agent, with its acceptance criteria and the files or service it touches. Pieces that would change the same files go
   in the same item, or one after the other.
2. **One agent, one claimed item.** Each agent or subagent claims its item (`action: claim`) before writing any code, and
   names a whole service or folder with `action: claim_files`. When you start a subagent, give it the item id and tell it
   to claim it, to commit only inside its files, and to release the item when it stops.
3. **Respect other claims.** Before starting, `vfs_requirements (view: list)` shows what is In progress and who holds it. A
   refused claim, or a `claimWarning` on a file, means another agent is on it: pick another item, or leave a note and ask
   the person. Never edit around a claim or take over another agent's item.
4. **Talk through notes.** Hand-offs, questions and "this is ready for you" go in `vfs_notes (action: leave)(to="agents",
   text, path?)`; read yours with `vfs_notes` when you start and before you finish.
5. **Finish cleanly.** Each agent moves its item to `done` only when its criteria hold (preview and Quality green), or
   releases it (`action: release`, status `todo`) with a note on what is left. The agent that split the work checks the
   board at the end: every item done or released, none left stuck In progress.
