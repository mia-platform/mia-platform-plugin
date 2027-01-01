# Lanes: parallel work on a project's services

Part of the Mia-Platform rules, read when the task needs it.

## What a lane is

A project with lanes on lets several people and agents change it at once without stepping on each other. A **lane** is
one piece of work over some of the project's services: a branch `lane/<name>` in each of them, a preview of its own,
an owner. `main` of a service changes only when a lane is **merged** through the project's merge queue, one lane at a
time, after the quality gate. Only the lane's owner changes it; everyone can read it.

States: `active` (being worked on) → `merging` (in the queue) → `merged` (its tip is in `main`; a new push makes it
`active` again) → `finished`; or `abandoned`. Finished and abandoned lanes are archived later.

## Working in a lane on the Mac (mia-flow CLI)

- The main linked folder (made by `mia-flow import` / `mia-flow sync`) keeps `main`; while lanes are on its sync may be
  pull only. Each lane is a folder of its own, by default `<main folder>/.flow-lanes/<name>/`: a git worktree per lane
  service on branch `lane/<name>`, symlinks to the other services (read only), and its own `.flow-sync/` (its own
  sync: one `mia-flow sync` per folder).
- In a lane folder, **edit only inside the lane's service folders**. Everything else (the symlinked services, the main
  clones, other lanes' folders) is outside the lane: read it, never change it. If the task needs another service, say
  so and offer `/flow lane add <svc>` (or `mia-flow lane start <name> --service <svc>`): the person adds it.
- The lane's sync sends your edits to Mia-Platform's branch `lane/<name>`. Never `git push` to Mia-Platform's `main`, never merge into
  `main` yourself, never `git pull origin main` into the lane branch (that would send `main`'s files as lane changes):
  `main` comes in only through `mia-flow lane update`.
- Check the lane: `mia-flow lane status -o json --dir <lane folder>` (per service `ahead` / `behind` main, overlaps
  with other lanes that change the same files, preview URLs, queue position; `--offline` reads the last answer without
  the network). Its events are in `<lane folder>/.flow-sync/events.ndjson` (lines with `"event": "lane"`).
- Behind main (`behind` > 0, or a `main moved` event): suggest `mia-flow lane update` before merging; a conflict
  leaves `<<<<<<<` markers to fix and save.
- An overlap (`! auth-refactor (bob) also changes src/auth.js`) is a warning, not a block: tell the person, keep the
  change small in those files, and expect a conflict at the second merge.

| Command (`-o json` for machine output, `--dir <folder>`) | Does |
|---|---|
| `mia-flow lane list` | the project's lanes (owner, state, services, preview, behind, overlaps) |
| `mia-flow lane start <name> --service <svc>…` | a new lane and its folder (on an existing lane: adds services) |
| `mia-flow lane status` | the lane, as above |
| `mia-flow lane preview [--wait] [--stop]` | the lane's preview (URLs per service) |
| `mia-flow lane update` | brings `main` into the lane |
| `mia-flow lane merge --wait` | merges into `main` through the queue (gate first) |
| `mia-flow lane publish` | a branch and merge request per service on its git host |
| `mia-flow lane finish --yes` / `abandon --yes` | closes the lane and removes its folder |

Merge, publish, finish and abandon change shared state: run them only when the person asks.

## In Claude Code (the plugin's mod)

The Mia Mia-Platform pane (`/flow`) shows the lane beside the sync: `lane fix-login · active · svc1, svc2`, ahead / behind per
service, overlaps, the preview and its URLs, the queue or the last merge result, the last lane events, and the buttons
Preview / Stop preview, Update from main, Merge, Publish, Finish. In the main folder it lists the lanes and has Start
lane. Commands: `/flow lane`, `/flow lane start <name> <svc…>`, `/flow lane preview [stop]`, `/flow lane update`,
`/flow lane merge`, `/flow lane publish`, `/flow lane finish`, `/flow lane add <svc>`. The mod refuses edits outside the
lane's service folders (and Mia-Platform MCP writes to a service outside the lane).

## Over MCP only (no local folder)

`vfs_lanes` reads (list, get, queue, events, preview); `vfs_lane` acts (start, enter, leave, add_services, update,
preview_start, preview_stop, merge, merge_cancel, publish, finish, abandon). `vfs_lane` `enter` makes this session's
file tools edit the lane (`services/<svc>/…` maps to the lane's copy) and refuses writes to other services
(`outside_lane`). Without `enter`, lane files are at `.lanes/<name>/services/<svc>/…` (owner writes only).
