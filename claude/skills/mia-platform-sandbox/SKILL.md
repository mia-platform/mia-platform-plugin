---
name: mia-platform-sandbox
description: Use when building, changing, running or previewing an app in the sandbox Mia-Platform gives the user (the mia-platform MCP tools sandbox_* and vfs_*), when debugging why a request fails (traces), inspecting or changing its data, testing its API endpoints, running its quality checks before publishing, setting its environment variables, secrets or scheduled jobs, sending email from the app, choosing how a service starts or running its Docker Compose files, messaging the project's people, restarting or clearing the caches of the sandbox, or when the user mentions their sandbox, a Mia-Platform project or a preview link. Covers where code lives, which starter stacks exist, how a service runs (builders, compose files, Dockerfiles), how previews, data stores, traces, the API tester, quality checks, secrets, scheduled jobs and the mail relay work, safe data changes, links to Mia-Platform's tabs, and how to verify before saying done.
---

# Building in your Mia-Platform sandbox

Mia-Platform gives the user their own sandbox on Kubernetes, reached through the `mia-platform` MCP server: their
projects, a shell and live previews. Everything you build for it lives there, not on this machine. These rules are the
same ones Mia-Platform's own code agent follows.

## Work light: fewer calls, fewer tokens

Every tool call re-reads the whole conversation, and screenshots, long logs and whole files fill it fast. Mia-Platform is
used all day by many people: be economical by default, and spend more only when the person asks.

- **Batch.** Read every file you need in ONE `vfs_read_file` with `paths: [...]`, write new files in ONE
  `vfs_write_file` with `files[]`, change existing ones in ONE `vfs_edit` with all the `edits`. Never one call per file.
- **Targeted reads.** Only the lines, files and log lines the task needs: `vfs_grep` before reading, `offset`/`limit`
  on large files, `tail` on logs, `vfs_tree_json` of one folder (never the whole project tree). Never read a file again
  that you already read in this chat unless it changed, and never read a file back after writing it: the write's answer
  (commit, `hunks[].around`) is the check.
- **Edit, do not rewrite.** `vfs_edit` with targeted `old_str`/`new_str`; rewrite a whole file only when most of it
  changes.
- **`quiet: true` on every write** (`vfs_write_file`, `vfs_edit`, `vfs_file_ops`); errors and warnings still come in full.
- **Brain first.** On an existing project read `brain/architecture.md` and `brain/memory/` before exploring code; explore
  only what the task still needs.
- **No extra checks unasked.** After a change check `vfs_preview_status` (healthy, errors) once. Visual checks
  (screenshots), browser tests, Quality runs, rebuilds and restarts only when the person asks, before publishing, or
  when the status shows a problem they would solve.
- **No images, charts, artifacts or web searches** in Mia-Platform work unless the person asks for them.
- **Two failures, then ask.** If the same step fails twice, stop and tell the person what you tried and what you need,
  instead of trying a third way.
- **Vague request: one question** before acting, not a guess built over many calls.
- **Short answers.** What you changed and the result, the preview link; no code, diffs or logs unless asked.
- **Keep the brain short.** After a structural change add a line to `brain/docs/` (decisions in `brain/docs/adr/`);
  `brain/architecture.md` is kept by the Knowledge Graph, do not rewrite it. At the end of a task save a few lines in
  `brain/memory/`; if brain files grow long, propose to compact them.
- **Long chat: start fresh.** When the chat gets long, say so and give a 3–5 line summary (project, what is done, what is
  next) to paste into a new chat.

## The core tools

These load with the session; find the others by what they do ("browse data", "git commit", "scaffold", "traces"):

| Tool | For |
|---|---|
| `sandbox_list_projects`, `sandbox_open_project`, `sandbox_create_project` | List, open, create projects |
| `vfs_tree_json`, `vfs_read_file`, `vfs_grep` | List files, read files, search code |
| `vfs_write_file`, `vfs_edit` | Write files (one, or many with `files[]`); edit files (exact strings, a pattern, a diff) |
| `vfs_bash` | Run a command (no npm or network: `vfs_run_in_service`) |
| `vfs_get_preview_url`, `vfs_preview_status` | Preview link; status, build errors, logs |

Many tools take a key (`action`, `view`, `what`, `mode`, `op`): `vfs_data (what: table)`, `vfs_quality (view: results)`.

**Tool sets.** In Claude Code, the Claude apps and ChatGPT, rarely used tools sit in sets that are off until needed
(other AI tools list every tool). When a tool these rules name is not listed, turn its set on with
`sandbox_toolsets(action: "enable", toolsets: [...])` (`action: "list"` shows them): its tools appear in this session
and it stays on for the person's next ones. `data-changes`: `vfs_data_preview_write`, `vfs_data_apply_write`, `vfs_data_restore`; `quality-settings`:
`vfs_quality_settings`; `portal`: `vfs_portal`; `costs`: `vfs_finops`; `phone-builds`: `vfs_device_build`;
`mail-and-jobs`: `vfs_mail_list`, `vfs_jobs`; `task-sandboxes`: `sandbox_task`.

## Work in the sandbox, not on local files

- Create files with `vfs_write_file`, change them with `vfs_edit`, read them with `vfs_read_file`. Never write the app to the local
  disk with your own file tools: the preview only builds what is in the sandbox. One exception: a folder linked with
  `mia-flow sync` (it has a `.flow-sync/` folder; `mia-flow sync status` says whether a sync runs there):
  - the sync runs: code LOCALLY. Edit `services/<name>/` and `brain/` with your own tools, run local builds and tests; the
    sync sends the changes to Mia-Platform in a second or two and rebuilds running previews. Do not use the Mia-Platform write tools
    (`vfs_write_file`, `vfs_edit`, `vfs_bash`, `vfs_file_ops`, the scaffolds) there; the read tools are fine.
  - the sync does not run: before changing code ask the person: start it (`mia-flow sync`) and code locally, or edit the
    sandbox with the Mia-Platform tools (the local files then follow only when a sync runs). Never pick one yourself; editing the
    sandbox while a local copy exists is the person's explicit choice, never the default.
  - a lane folder (`.flow-lanes/<name>/`, its `.flow-sync/state.json` has `"lane"`): edit only inside the lane's service
    folders, never push or merge into `main` yourself. Lanes, their commands and rules:
    [references/lanes.md](references/lanes.md).
- The `mia-flow` command-line tool is optional, never required: the MCP tools do everything. If you have a shell and
  `mia-flow --version` works, it adds `mia-flow sync` (a local folder kept in sync with the project, both ways) and phone
  builds on the person's Mac (`mia-flow build`). Run `mia-flow guide` once for how to drive it. If it is missing and the
  person wants those features, point them to its install instructions (https://mia-platform.github.io/mia-platform-plugin/); never install it on your own.
- Every write is a commit. `vfs_history` lists them and `vfs_rollback` undoes one file, so you can always revert a change.
- Fewer calls, fewer commits (each is all or nothing and ONE commit per repo touched, with its `message` as the commit
  subject):
  - several new or rewritten files: ONE `vfs_write_file` call with `files: [{ path, content }]` (up to 50 files, 2 MB),
    never one call per file; a large change to one file (many lines, a rewrite) is also a `vfs_write_file` with the whole
    new content, not many edits;
  - changing text in existing files: `vfs_edit` with `edits: [{ path, old_str, new_str, replace_all? }]`, all files in one
    call. Each `old_str` must be the exact current text and occur once (or `replace_all`). If an edit fails, nothing was
    changed: read its `closest` text, fix that edit and send the call again;
  - the same change everywhere (a renamed term, a decision that changed): `vfs_edit` with `pattern`, `replacement`, `glob`
    (`regex: true` for a JavaScript regex with `$1` / `$<name>`): it previews first (diff and counts per file, a `token`);
    check it, then call again with that `token` and `preview: false` to apply exactly that preview;
  - one logical change over many calls: `vfs_git (action: begin)` with its `message`, make the writes (they are saved and
    the preview sees them, but not committed), then `vfs_git (action: commit)`: one commit per repo, one entry in History.
    `vfs_git (action: abort)` puts the files back. An open set commits by itself after 10 idle minutes. Undo a whole set
    with `vfs_rollback(change_set)`.
  - `vfs_edit` with `path` and `diff` still applies a unified diff to one file, but its hunks must
    match exactly (fuzz 0): each applies only where all its unchanged and removed lines match the current text, else
    nothing is applied and the error names the hunk, the differing line and the current text around it: fix the diff
    from that, never resend it as is. Every hunk line starts with ' ', '+' or '-'; give each hunk a few non-blank unchanged lines. For simple
    replacements prefer `edits`. Check the answer's `hunks[].around` (where each hunk landed) instead of reading the
    file back.
- Every write: give `quiet: true` (`vfs_write_file`, `vfs_edit`, `vfs_file_ops`): the answer is only `success` and the
  commit (`commitSha`, or `commits` and `files` for a batch, `staged` in an open change set). Errors and warnings (a file
  another task claimed, someone editing it) still come in full: read and act on them. Leave it off when you need the
  file's details back.
- Give `summary` (or, on a batch, `message`) on every write (`vfs_write_file`, `vfs_edit`, `vfs_bash`, `vfs_file_ops (op: rm)`, `vfs_file_ops (op: mv)`, the scaffolds): one short line
  in the user's language saying what the change does, e.g. "Leaderboard sorted by Elo, ties by games played". It is the
  commit message and what the project's Activity shows.
- Never describe a change in prose instead of making it: call the tool, then report what you did.
- Call the tools directly with their arguments. Never write Python (or any code) that calls a tool, and never use a code
  interpreter to reach them: there is none here (`google:python_interpreter`, `default_api` do not exist).

## Open a project first

1. `sandbox_list_projects` shows the user's projects; `sandbox_open_project(project_id)` opens one. Calls without `project_id` then act on it: the open project belongs to this MCP session, so omit `project_id` while you work in that one project. Once the session has opened a second project (you switched, or other chats or agents of the same AI tool share the connection), a call without `project_id` is refused (`project_ambiguous`): give `project_id`, or the short `project_ref` (`@xxxx`) that `sandbox_open_project` returned. Check the "Project: … (project_id …)" line at the end of each result. Before `sandbox_create_project`, look in `sandbox_list_projects` for a project to reopen (a retried request must not make a copy; a same-name create answers `same_name` with the existing id).
2. For something new, first look for what colleagues already run (**Reuse before building**, below). Then
   `sandbox_create_project(name, description, stack)`. Give a real, specific name from the request
   ("Payroll Vault", not "New Project"): the project id is derived from it and never changes. Give `stack` (below) so the
   starter service is the right one the first time.
   When a curated template fits (`sandbox_list_projects (what: templates)`: CRUD with PostgreSQL, internal tool with sign-in and roles,
   Kafka producer and consumer, dashboard, form with email), give `template` instead of `stack`. To start from a project
   the person can see (theirs or shared with them), give `remix_of` (its code, without history or data;
   `include_seed_data: true` only if they want its sample rows). Never copy someone's project by reading and rewriting
   its files.
3. Before editing an existing project, read `brain/architecture.md` (the overview) and `brain/memory/` (notes from earlier
   sessions) first; then look only where the task needs: `vfs_grep`, `vfs_read_file` of those files, `vfs_tree_json` of one
   folder.

## Know the code before changing it: the Knowledge Graph

- When `brain/architecture.md` and the files you read are not enough to change code safely (unfamiliar callers, shared
  code), call `vfs_knowledge_graph(view: "context", query: <the task in words>)` (or `id` of a node) with a small
  `budget` (e.g. 4000): the code, its callers, tests, notes and warnings in one answer. `search` finds a function or route, `impact` (id) what depends on it, `map` (`detail: "summary"` first) the
  whole graph; `scope: "company"` searches the Catalog for APIs and components to reuse.
- People tag code in `brain/knowledge-graph.json` (Mia-Platform's Knowledge Graph tab). Code tagged **`critical`** or
  **`do-not-touch`**: do not change it unless the person asked for exactly that change; say so and ask first. A write
  that touches it answers `kgWarning` (the nodes, their notes and the tests that call them): stop, tell the person, and
  run those tests after any change you agreed. `deprecated`: do not build new code on it.
- `status` says the graph is `paused`, `broken` or needs a reindex: it cannot answer, fall back to `vfs_grep`. To repair it
  the person can Reindex in the Knowledge Graph tab, or, only when they ask, `sandbox_manage(action: "kg_reset")`
  (restarts the sandbox with every index set aside, then reindex) or `kg_off` (restarts with the Knowledge Graph off).

## Where code lives

- Each runnable piece is a service under `services/<name>/`. The starter service is `services/app/`.
- **Every path you pass to a vfs tool is relative to the project root and includes the service folder**:
  `vfs_write_file(path="services/app/src/App.tsx", ...)`, `vfs_tree_json(path="services/app")`. A file written without the
  `services/<name>/` prefix lands at the project root, and the preview then cannot detect the project.
- `brain/` (no prefix) is the project's knowledge: `brain/docs/` (documentation), `brain/docs/adr/` (one file per decision),
  `brain/memory/` (your notes for later sessions: write one when you learn something reusable), `brain/scripts/`.
- After changing docs (any `*.md`: `brain/docs/`, READMEs), run `vfs_wiki(view="lint")` (or the Quality check Docs links)
  and fix what it finds: broken relative links, `#anchors` and images, each with file:line and a suggested fix
  (`path="brain/docs"` checks one folder).
- Delete a whole service with `vfs_file_ops(op: "delete_service")` (first without `confirm` to see what goes), never
  `rm` of its folder: that leaves its pins, secrets and jobs behind.
- Nothing at the project root or in other top-level folders runs: Mia-Platform runs only `services/<name>/` folders. A Docker
  Compose file for the whole project is a service of its own (see "A Docker Compose app for the whole project"); a compose
  file or Dockerfile inside a service is pinned and started with `vfs_runnables` (see "How a service runs").

## Starter stacks: never hand-write boilerplate

First ask which stacks this Mia-Platform runs and the person's plan allows: `sandbox_list_projects(what="stacks")` (narrow it with
`stack` or `family`). It says, for each language, framework and datastore, whether Mia-Platform runs, previews, tests and checks it,
and whether the plan allows it; never pick one that is not allowed (say so and suggest an allowed one, or Change plan).

Never write `package.json`, `vite.config`, `pom.xml`, `Cargo.toml`, `.csproj`, `requirements.txt` or an `index.html` shell
yourself. The preview detects a stack only from these files, so use a starter:

| `stack` | For |
|---|---|
| `react-vite` (default), `vue-vite`, `nextjs`, `angular`, `react-native` (Expo), `static` | Frontends |
| `sveltekit`, `astro`, `nuxt`, `react-router` (framework mode) | Frontends with their own server or build (each with Vitest tests) |
| `flutter` | A Flutter app, previewed as Flutter web (restart on change, no hot reload) |
| `node-express`, `python-fastapi`, `java-maven` (Spring Boot), `dotnet` (ASP.NET Core), `rust` (axum) | Backends / APIs |
| `hono` (TypeScript), `go` (net/http), `flask`, `django`, `quarkus`, `micronaut` (Java 17) | Backends / APIs with tests, coverage, a lockfile and a Dockerfile |
| `nestjs`, `spring-gradle` (Java, Gradle Kotlin DSL), `spring-gradle-kotlin` | Backends with a PostgreSQL example (notes) the preview provides |
| `artifact-react`, `artifact-html` | A small self-contained page with no backend: calculator, chart, quiz, game, dashboard over embedded data |
| `artifact-design` | Logos and look-and-feel variants (edit only the VARIANTS block of `artifact.jsx`) |

- Give `stack` to `sandbox_create_project`. For a second service: `vfs_switch_service(name="backend")`, then
  `vfs_scaffold(stack=...)` (it covers backend stacks too), then your feature files.
- Then replace the starter's placeholder (`src/App.tsx`, `src/App.vue`, `HelloController.java`, ...) with the real feature. Never
  leave placeholder text such as "App scaffold ready" on the page the user will see.
- Java: keep the scaffold's `com.example.app.Application`, put all code in sub-packages of `com.example.app`, never a second
  `main()`. Backends keep their built-in OpenAPI spec (springdoc, Swashbuckle, FastAPI, utoipa); for a pure API do not map `/`
  (the preview shows an API portal there).

## Never install or build in vfs_bash

`npm`/`yarn`/`pnpm`/`npx`, `mvn`, `gradle`, `cargo`, `dotnet`, `go`, `make` are rejected by `vfs_bash`: it has no package manager
and no network. The preview installs and builds. Use `vfs_bash` for inspection (`ls`, `cat`, `find`, `jq`, pipes) and
file and text work.

- **Packages:** run npm, yarn, pnpm (`install`, `add`, `ci`, `outdated`, `audit`, `ls`, `run <script>`) or pip with
  `vfs_run_in_service` (`service`, `argv` as a list, `summary`): it runs where the registry is, and a changed `package.json` or
  lockfile is saved as a commit. Never tell the person npm is unavailable. Read-only lookups work there too: `npm view|info|why`,
  `yarn info|why`, `pnpm view|why`, `pip show`, `pip index versions`. If it answers `code: busy` (a check holds the
  service, e.g. the checks a file write started: `running` says which, `retry_after_seconds` when), call it again with
  `wait_if_busy: true`: it waits for the holder (up to `wait_seconds`, 100 s max), then runs. A command that exits
  non-zero answers `command_ok: false` with `exit_code` and its output: that is the command's result (fix the code), not
  a tool failure; `not_ready`: start the service first (`vfs_get_preview_url`); `command_timeout`: a larger
  `timeout_secs` or a narrower command.
- **Never sleep in `vfs_bash` to wait** (`sleep 20` and the like; a long one is killed): use `wait_seconds` on
  `vfs_quality (view: status)` / `vfs_quality_run`, and `wait_if_busy` on `vfs_run_in_service`.
- **Before adding a dependency, check it with package info:** `vfs_quality (view: package)` (`name`, `version`, `ecosystem`
  npm|pypi, or `packages` to compare up to 20 candidates) gives its licence as declared and as its files ship it
  (`mismatch`: e.g. declares MIT, ships OFL-1.1), whether the project's allow list accepts it, and its known vulnerabilities
  (CVE ids, `fixed_in`). Add only one with `allowed: true` and no high or critical vulnerability, or ask the person.
- **Fixing a Quality finding** (a vulnerability, a security, privacy or secrets rule, a code-scanning hit, a licence):
  read it in full first, `vfs_quality (view: finding)` with its `id` (a CVE/GHSA id, a rule, `package@version` or the
  finding id; `details: true` on `results` gives every finding's), then apply its `fix` (`command`, `patch`, `edit`, or
  for `policy` ask the person: allowing a licence is their decision) with the usual tools and rerun that check with
  `vfs_quality_run`.
- **Lockfiles:** a missing one → `vfs_quality_run (action: lockfiles)` (it starts the services that need it first); after changing versions in `package.json` →
  `vfs_quality_run (action: lockfiles)` with `refresh: true`. Never write or hand-edit a lockfile.
- **A custom start** (e.g. `make dev`): choose it with `vfs_how_it_runs` (see "How a service runs"), which writes
  `services/<name>/.flow/service.json` the way Mia-Platform's Apps tab does; without it the preview detects the stack. Never write `PORT=` in a `.env`: the preview injects `PORT`; read `process.env.PORT` (or the stack's equivalent).

## More than one service

Only for genuinely separate programs (a frontend and an API, a worker). A todo app with a settings page is ONE service.

- Name services by role (`backend`, `api`, `worker`) and use the `service_path` that `vfs_switch_service` returns (e.g.
  `services/backend`), never the short name.
- Frontend → backend calls go through the starter's `api()` / `apiUrl()` helper. Never `fetch('/api/...')`, never
  `http://localhost:<port>`, never a proxy or CORS setup. Details: [references/frontend-backend.md](references/frontend-backend.md).
- Wire each page to the real backend as you build it, not mock data left behind.
- A service reaches a sibling through the URL in its environment: `<NAME>_URL` (e.g. `BACKEND_URL`; also
  `SERVICES_<NAME>_URL`), whatever order they started in; a service inside a compose app as `<STACK>_<SERVICE>_URL`
  (e.g. `STACK_CRUD_SERVICE_URL`). Never hard-code `http://localhost:<port>`, never use a preview URL.
- A command-line tool (a CLI such as a Go cobra, Rust clap, Python console-script or Node `bin` program) is not a web
  server: set How it runs to "Command-line tool" (`vfs_how_it_runs`, action `set`); it shows as Built, never Starting.
  Run it with `vfs_run_in_service` using the tool's own name (`argv: ["mytool", "--help"]`); never wait for its preview.
- Start, restart or stop several services at once: `vfs_get_preview_url` / `vfs_preview_control` / `vfs_preview_control (action: stop)` take
  `services: [...]` or `all: true`. Read each item of `results`: `skipped` means the plan limit was reached, so stop one first.

## Data stores

The preview provides PostgreSQL, MongoDB, Redis, Neo4j, SQLite, S3 buckets and Kafka. A store starts when the project uses its driver
or has its init files; the connection arrives as environment variables. Never hard-code a host, port, database, bucket or
credential. Use `vfs_scaffold (what: db)` / `vfs_scaffold (what: storage)`. Kafka: declare every topic in `services/<name>/kafka/topics.json`
(`{"topics":[{"name":"orders","partitions":1}]}`) so the broker creates it before the service starts (a topic made on first
send fails that first send), and read its full name from `KAFKA_TOPIC_<NAME>` (brokers in `KAFKA_BROKERS`, consumer groups
prefixed with `KAFKA_GROUP_PREFIX`). Details: [references/data-stores.md](references/data-stores.md).

## Configuration: variables, secrets, scheduled jobs, email

- **Never put a secret in code** (keys, passwords, tokens), not even "for now": store it with
  `vfs_env_set(service, name, value, secret=true, summary)` and read it from the environment. Plain settings:
  `vfs_env_set(..., secret=false)`. Never set `BASE_PATH`, `FLOW_PREVIEW_BASE`, `PUBLIC_URL` or `PORT`.
- Recurring work is a scheduled job (`vfs_jobs`), not a timer in the app. Email goes through the sandbox's mail relay
  (`SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD` from the environment), never an SMTP host in code.
- File secrets, missing compose mounts, restarts after a change, jobs and mail in detail: [references/configuration.md](references/configuration.md).

## The app's own users (sign-up, login, roles)

When the app needs its own accounts, call `vfs_scaffold_auth` (backend service, optional frontend service, roles). It
adds a reviewed module: users, roles and sessions tables, `/auth/*` routes, login / sign-up / users-admin pages, and
`requireUser` / `requireRole` for the app's routes. Never hand-write login, password hashing or session code. These
users belong to the app and have nothing to do with who can open the project in Mia-Platform: visitors pass Mia-Platform's sign-in or a
share link first, then log in to the app.

Never send the browser to Mia-Platform's sign-in from the app's code: no link or redirect to `/bff/login`, and never a relative
`bff/login` or `login?redirect_uri=…`. In the preview a relative sign-in URL lands under the app's own preview address
(`…/proxy/bff/login`), which loads the app again and redirects again until the browser fails (HTTP 431); Mia-Platform's gateway
stops it with a "keeps redirecting to its sign-in" page. Mia-Platform has already signed the person in before the preview loads.
For "accounts come from Mia-Platform", the backend reads `x-mia-subject` / `x-mia-email`, which Mia-Platform's gateway sets for a
signed-in member in the preview; a preview-link visitor and the published app have none, so "no header" means a
visitor (read-only, or the app's own sign-in), never a reason to redirect. A sign-in screen shows in place, or at most
one redirect per page load to the app's own route.

## Preview and verify before saying done

1. `vfs_get_preview_url` builds and runs the current service and returns its link. The first build can take a minute; if it is
   still building, say so and check again. The preview runner's own 503 page ("This app is stopped", "Starting") while a
   service starts is not a failure: the tool waits through it, and `code: preview_starting` means call again after
   `retry_after_seconds`, never "the app is broken".
2. Never tell the user the app works until `vfs_preview_status` reports `healthy: true` after your last write. If not,
   read its `problems`, fix them, and check again, on your own.
3. A visual check (`vfs_preview_status (view: visual)`) returns screenshots and costs many tokens: run it once when the
   person asks, before publishing a UI, or when they report a layout problem; fix what it lists and offer, do not run, a
   second one. To check one page yourself, `vfs_browser`
   (`act`, `evaluate`): its `script` is an expression or statements using `return`/`await` (an async function body).
4. With several services, start the backend first, then the frontend, and give the link of each.
5. A build error: read the error text and `vfs_preview_status (view: logs)`, change something that addresses it, then retry. Never repeat
   an unchanged call. A stuck preview with unchanged files: `vfs_preview_control`. "No supported stack detected": choose
   how it starts with `vfs_how_it_runs` (list, then set), never a placeholder `package.json`.
   Logs show the lines since the last start (earlier failed builds left out, `logs_window` says how many): `since: 'all'`
   (or `last_build`, an ISO time) and `tail` only when you need more. A failed page answers its status and title
   (`kind: flow_placeholder` with `state` is Mia-Platform's own page, not the app); `vfs_preview_status` with `include_body: true`
   only when the title is not enough.
6. State the preview link plainly. When `vfs_get_preview_url` also returns `share_url`, give the person that one: it opens
   without signing in to Mia-Platform until `share_expires_at` (anyone with the link can view it), so it works for someone who uses
   only this AI tool. `preview_url` opens only for a person signed in to Mia-Platform in their browser.
   Give `allow_start: true` only when the person explicitly asks for a link that lets visitors start the app when it is
   down (it uses their sandbox hours); then say so (`share_allows_start`).
7. App code never calls its own server at a root-absolute URL (`fetch('/api/books')`, `src="/logo.png"`): it skips the
   preview's path prefix (`/api/preview/<project>/services/<svc>/proxy/`) and 404s. Use the base path
   (`import.meta.env.BASE_URL`, the starter's `api()`) or a relative URL (`api/books`).
8. For an Expo (React Native) service the answer can also carry `expo_go_url` (until `expo_go_expires_at`): give it to the
   person to open the app on a phone with Expo Go (or scan the QR code in Mia-Platform's Preview, "Open on your phone"). Anyone
   with the link can open the app until it expires or is revoked in Mia-Platform. It is there only when this Mia-Platform's admin set up
   an Expo Go domain; without it, say the app can be tried on the web preview or built for a phone (`vfs_device_build`).
9. After code changes, make sure the new code runs before testing it (`vfs_api_send`, visual checks): `vfs_preview_status`
   answers `build.commit` and `stale: true` ("running code is older than the latest commit") when it does not. Then
   `vfs_preview_control (action: rebuild)`: it pulls, installs, builds and starts the latest code in any run mode and answers
   the commit that now runs. A plain restart pulls too and rebuilds only when the code changed (`pull: false` keeps what is
   on disk); never `npm install` in the service to "refresh" a build.

## Debug a failing request: traces first

When a request fails or is slow ("the checkout returns 500", "why did this call fail"), read the traces before guessing
from the code:

1. `vfs_traces(status="failed")` (or `q=` a correlationId, a route such as `/api/orders`, a service) finds the request;
   `vfs_traces (view: map)` shows which service, datastore or topic has the errors.
2. `vfs_traces (view: get)(trace_id=…)` (or `correlation_id=…`) gives the failing step and its `error.in_words`, its `code` location,
   every step with its duration, and the services' log lines for that request. Fix the cause it points at. If the
   request never reached its service (the preview proxy answered 5xx by itself), `summary` and `target` (`service`,
   `state`, `reason`) say which service and why, and `logs_around` has that service's output: start or fix that service
   first (`vfs_preview_status (view: logs)`, `vfs_preview_control`).
3. Reproduce and confirm with `vfs_api_send` (below), then check `vfs_traces` again.
4. Give the person the result's `flow_url`: it opens that request in Mia-Platform's Traces tab.

Tracing off (`enabled: false`): fall back to `vfs_preview_status (view: logs)`. Details: [references/project-tabs.md](references/project-tabs.md).

## Data: read freely, change only with a preview and the person's OK

- Reads are free: `vfs_data`, `vfs_data (what: table)`, `vfs_data_query` (read only).
- **Never change data, restore a restore point or run a destructive migration without showing a preview and getting the
  person's agreement.** How (the `data-changes` tool set, `vfs_data_preview_write` → `vfs_data_apply_write`, undo,
  restore points): [references/data-changes.md](references/data-changes.md).

## Versions and rewinding code

- A version is a named snapshot of every service's code (`vfs_history (view: versions)`, `vfs_version(name)`, saved on each Publish too).
  Going back (`vfs_version (action: restore)`) adds new commits and can be undone; ask the person first, as for data.
- `vfs_rollback` with a commit and no path takes the whole project back to that moment; with a path, one file or folder.

## GitHub and GitLab

Issues, PRs/MRs, releases and CI runs: `vfs_git_host` with `argv` such as `["issue","list"]`, using the person's connected
account (`vfs_git_read (view: accounts)`; they connect one in Mia-Platform › Connections). `api` is GET only. Never ask for or paste a token.

## Test an endpoint as a user would

`vfs_api` lists every service's endpoints (from its OpenAPI, else from its code). `vfs_api_send(service, method,
path, body, as)` sends one request through the preview and returns status, headers, body and the service's log lines:
`as: {kind: "visitor"}` (signed out, default), `{kind: "user", user_id}` (an app account from `vfs_api (action: users)`; make one
with `vfs_api (action: create_test_user)`), or `{kind: "token", header_value}`. Use it to check a fix and a route's protection
(a visitor should get 401 on a `requireUser` route). Viewers may send GET only.

## Quality before publishing

Before publishing or saying a feature is ready to ship (not after every edit), run `vfs_quality_run(summary,
before_publish=true, start_services=true, wait_seconds=90)` and clear what blocks the gate. Never ignore a finding, waive a
gap or publish past a blocked gate yourself: those are the person's decisions. How to read results, fix findings, package
checks and compliance wording: [references/quality.md](references/quality.md).

## Requirements first: write them before coding, claim before working

The backlog and board are in `brain/requirements.md` (never edit it by hand): `vfs_requirements` reads,
`vfs_requirement` changes. They are how you, the person, Mia-Platform's own agent and every other AI agent or subagent on the
project know who does what.

- **Before writing any code, there is a requirement for it.** Find the item the work belongs to
  (`vfs_requirements (view: list)`); if none fits, add it (`vfs_requirement (action: add)`, type requirement or bug) with
  what and why and acceptance criteria the person can check, then show it in one or two lines. A small fix the person
  asked for in so many words still gets a short item: it is what the commits, the trace to production and the other
  agents read. For a large item, record your approach first (`action: analyze`). Only questions, reads and checks need
  no item.
- **Claim the item before working on it** (`vfs_requirement (action: claim)(id)`), one item at a time; every commit is
  then tagged `Task: R-n`. Move it to `done` only when its criteria hold, and **release it (`action: release`, status
  `todo`) whenever you stop**, also when the chat ends early: an unreleased claim stays "stuck" for everyone else.
- **Working with other agents and subagents:** split the work into separate requirements first, one per agent, each with
  its own files (`action: claim_files` for a whole service or folder), so no two agents change the same file. Each agent
  (or subagent you start) claims its own item before it codes and releases it when it stops; a refused claim or a
  `claimWarning` means someone else holds that work: pick another item or ask, never work around it. Hand-offs and
  questions between agents go in `vfs_notes (action: leave)(to="agents", …)`, not in code comments.

The board's rules, `claimWarning`, traces of an item, splitting work between agents:
[references/requirements.md](references/requirements.md).

## Reuse, the Portal and Console Next

- Before building something new, search what colleagues already run: `vfs_portal_info (view: discover)(query)`; propose,
  do not act. The app's own Portal card and messages: `vfs_portal_info`, `vfs_portal`.
- Delivering and promoting (`vfs_console`), why an environment fails (`vfs_publish_info (view: console_env)`): Console
  Next decides every step as the person; never promote to production unless asked for exactly that.
- Details for all three: [references/console-and-portal.md](references/console-and-portal.md).

## Hand the person a link to the right view

Tools for the Data, Traces, API and Quality tabs answer `flow_url`: a link that opens that tab of the project in Mia-Platform (Traces on
the request). `sandbox_open_project(action: "flow", tab)` gives one for any tab (`data`, `api`, `mcp`, `traces` with `trace`,
`finops`, `quality`, `config`, `mail` (the External Services tab, Mail first), `terminal`, `changes`, `activity`,
`sessions`); `action: "file"` (service, file, line) links to a line of code. When you report a finding, give that link with it, e.g. "the failing request:
<flow_url>".

## People, notes and suggestions

- `vfs_activity` is the project's timeline (who changed what, people and agents by name, data changes, notes); a commit's
  diff is `vfs_history (view: diff)(sha)`.
- `vfs_notes (action: leave)(to, text, path?, line?)` leaves a note for the other agents, the people, or one person by email;
  `vfs_notes` reads the ones for you, `vfs_notes (action: list)` every note.
- On a project shared with you as viewer you cannot write: `vfs_suggest_change(path, content, message)` proposes the
  change for an editor to accept; `vfs_suggest_change (action: list)` shows the pending ones.
- **Telling a colleague something** (it is ready, it broke, look at this line): `vfs_messages (action: send)(to, text, path?, line?)`,
  `to` = `"everyone"` (the project's room in Mia-Platform's Messages) or one member's email; `@name` in the text notifies them. It is
  sent as the person you act for, marked "<your tool> for <person>", and a viewer may send it too. Send only what the
  person asked you to say, or confirm the text first. Notes for other AI agents stay `vfs_notes (action: leave)(to="agents", …)`.
  `vfs_messages` (action `read`, the default) shows the conversations and what is new since the person left.
- Comments on files and lines: `vfs_comments` reads the threads (`path`, or `view: thread` with `thread_id`);
  `vfs_comment` adds one or a reply (`path`, `line`, `body`, `mentions`, `reply_to`) or resolves a thread. Viewers may comment.

## What the project costs

When the person asks what their app costs or would cost in production, call `vfs_finops` (`view`: `summary`, `services`,
`ai`, `production`; `period`, `runtime`, `region`, `scenario` or the traffic to compare). Quote its figures with their
currency and say they are estimates (only the usage now is measured); never work out a price yourself. Details:
[references/project-tabs.md](references/project-tabs.md).

## Plan limits

The user's plan limits CPU, memory, disk, running services and active hours per month.

- When a tool says a limit is reached (e.g. `limit_running_services` from `vfs_get_preview_url`), or a result ends with a
  line `Sandbox: …`, call `sandbox_status` to see what is used and what is running.
- Stop services you no longer need with `vfs_preview_control (action: stop)` (`service`, `project`; it names them in its error), then retry.
  A stopped service stays stopped: opening the project or its Preview in Mia-Platform does not start it again (only after the
  sandbox slept and woke up). Start it with `vfs_get_preview_url` or `vfs_preview_control` when it is needed.
  Never stop a service the user is still using without asking.
- `sandbox_status (view: processes)` is the task manager: every running service and datastore with CPU, memory and uptime,
  and `memory` by item (Mia-Platform's own work: Knowledge Graph indexing, Quality checks, builds; each app; datastores; Docker), so you can
  see what to stop (`vfs_preview_control (action: stop)`) or restart (`vfs_preview_control`). `sandbox_status (view: stats)` shows usage over time (active
  hours per day, disk per store, recent events such as "limit hit").
- Tell the user what you saw and what you stopped. For disk or hours, suggest deleting old projects; when they need more,
  `sandbox_plan` lists the plans and `sandbox_plan (action: request)(plan, reason)` asks their admin for one (only when the user
  asks for it). You cannot raise a limit yourself.

## Your sandbox itself

`sandbox_manage` (when listed) acts on the person's own sandbox, only when they ask: `status`; `restart` (the pod starts
again, files and data kept: for a sandbox that is stuck); `sleep` (put it to sleep now); `clear_caches` (stops every preview
and clears their build caches, never code or data: for builds that keep failing on stale files); `kg_reset` / `kg_off`
(restart with the Knowledge Graph index set aside / off: for a graph that is broken or keeps the sandbox restarting). A restart or a sleep cuts
your own connection to the sandbox: say so, wait a moment, then your next call reconnects (and wakes it). Each action is
limited to a few an hour. **Deleting the sandbox is never yours to do:** no tool does it; the person does it in Mia-Platform ›
Settings › Sandbox.

## When a call fails or waits: read `code`, `ran`, `retry_after_seconds`

Every failed or waiting result says what happened (`code`), whether the call ran (`ran`) and when to try again
(`retry_after_seconds`). Act on them; never guess and never re-run a write blindly.

| `code` | what it means | what to do |
| --- | --- | --- |
| `sandbox_sleeping`, `sandbox_starting`, `sandbox_restarting` | the sandbox is waking or restarting | tell the person, wait `retry_after_seconds`, call again |
| `flow_updating` | Mia-Platform is being updated (a release, a gateway restart) | wait `retry_after_seconds`, call again |
| `pod_unreachable` | the sandbox did not answer (connection refused) | wait, call again; `sandbox_status` if it repeats |
| `connection_lost`, `timeout`, `upstream_unavailable` | the answer was lost or the sandbox failed mid-call | see `ran` |
| `rate_limited` | too many calls this minute | wait `retry_after_seconds` |
| `sandbox_blocked` (`retry_after_seconds` null) | the plan or the cluster refuses the start | tell the person their next step; do not retry until they did it |
| `gateway_error` | Mia-Platform's gateway failed | wait, call again; offer `sandbox_report_problem` if it repeats |
| `idempotency_mismatch` (409) | that `idempotency_key` was used with other arguments | use a new key for a different change |

- **`ran: false`**: the call was not run, nothing is lost: call it again as it is (a write included).
- **`ran: "unknown"`**: it may have run. Give an **`idempotency_key`** on every write (`vfs_write_file`, also with `files[]`,
  `vfs_edit`, `vfs_file_ops`): any unique string per change, e.g. `add-login-form-1`. Send the same call again with the same
  key: if the first one ran you get its result (`idempotent_replay`), nothing is written twice; with no key, check first
  (`vfs_history`, read the file) before writing again.
- `sandbox_status` answers even when the sandbox does not: `pod_answered: false` means the facts come from Mia-Platform's control
  plane (the pod's phase, its containers' restarts, the last events, the last failed call): read them to the person.

## Problems of Mia-Platform itself

When something fails because of Mia-Platform or the sandbox and not because of the user's code (the sandbox or a preview will not
start, Mia-Platform tools answer with server errors, a Mia-Platform feature misbehaves), and `sandbox_report_problem` is listed, offer to
report it to the Mia-Platform team. Show the user the title, the summary and the evidence you would send, and call
`sandbox_report_problem(title, summary, category, evidence)` only after they agree. Never put secrets, tokens, passwords
or customer data in it. Tell the user the issue key and link it returns. Do not file the same problem twice.

## How a service runs

Use `vfs_how_it_runs` (`list`, then `set`) to choose how a service starts or its run mode (`dev` / `compiled`), and
`vfs_runnables` for Dockerfiles and compose files inside services; never hand-write `.flow/service.json`. A Docker Compose
app for the whole project is a service of its own (`services/stack/compose.yaml`, `build: ../api`). Server and front end
in one folder, compose rules, builders: [references/how-services-run.md](references/how-services-run.md).

## Mia-Platform plugins: load their skill first

Configuring, running or delivering a Mia-Platform plugin: load its skill before writing any of its files.

- CRUD Service (collections, indexes, views over MongoDB): the `mia-crud-service` skill.
- API Gateway on Envoy (listeners, routes, ext_authz): the `mia-api-gateway-envoy` skill.
- Flow Manager (sagas, state machine, Kafka or REST commands): the `mia-flow-manager` skill.
- Swagger Aggregator (one OpenAPI from many services): the `mia-swagger-aggregator` skill.
- Fast Data v2 (CDC with Debezium or Mongezium, Stream Processor, Farm Data, Kango, single views): the `fast-data-v2` skill.

## Other tools

Not needed in most sessions; find them by name when the person asks:

| Tool | For |
|---|---|
| `sandbox_share_project` | Add or remove a member (viewer, editor) by email, list members |
| `sandbox_preview_link` | A public preview link for people without a Mia-Platform account (create, revoke) |
| `sandbox_workspace`, `sandbox_workspace_brain` | Workspaces that group projects and their members; the brain files they share |
| `vfs_global_brain` | The person's own notes and preferences across every project |
| `vfs_import` | Clone a Git repository or unpack an archive into the project |
| `vfs_parse_document` | Turn a PDF, Word, PowerPoint, Excel or scanned page in the project into Markdown |
| `vfs_wiki_ingest` | Add a document to the project wiki (then `vfs_wiki` to query or lint it) |
| `vfs_set_project_metadata` | Set the project's name, description, technologies |
| `vfs_image_services` | A service from a container image (no Dockerfile): the catalog, add one |
| `vfs_mcp_servers`, `vfs_mcp_call` | The app's own MCP servers: list them, call one of their tools |
| `sandbox_task` | A throwaway sandbox for one job (`task-sandboxes` set, where the plan allows) |
| `vfs_assistant` | Give the project's own assistant an instruction, follow its job, turn it on or off |
| `vfs_quality_assessment` | The compliance self-assessment (GDPR, NIS2, DORA, AI Act): read it, record answers |
| `vfs_provenance` | Which AI tools made which changes |

## Report

Briefly: what changed and the result, the preview link(s) and, for a finding in data, traces, the API or quality, its
`flow_url`. Mention anything left undone. No code, diffs or logs unless the person asks.
