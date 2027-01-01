# Data, Traces, API, Quality, Apps, Publish and FinOps tools

The tools behind Mia-Platform's Data, Traces, API and Quality tabs. They act on the open project (pass `project_id` or its `project_ref` once the session has opened several). Every answer is bounded: a cut list
says `truncated`, `shown`, `omitted` and how to see the rest (`next_offset`, `next_cursor`, `next_token`, a smaller
`limit`, a filter). Most answers carry `flow_url`, the tab in Mia-Platform to give the person.

## Traces: why a request failed

| Tool | Use it for |
|---|---|
| `vfs_traces (view: map)(since?)` | Which services, datastores and topics are called, by whom, with calls, errors, p95 and the last error. |
| `vfs_traces(status?, q?, since?, limit?)` | The requests, newest first. `status`: `failed` or `slow`; `q`: a correlationId, a traceId, a route, a service. |
| `vfs_traces (view: get)(trace_id \| correlation_id)` | One request: `error` (the deepest failing step: `in_words`, `message`, `type`, `code` file:line, `stack`), `steps`, and `logs` per service (span logs plus stdout lines carrying the trace id). A request that never reached its service (the preview proxy answered 5xx): `summary`, `target` (`service`, `state`, `reason`, `port`) and `logs_around` (that service's output around the request). |

| `vfs_traces_telemetry(since?, until?, service?, severity?, q?, trace_id?, limit?, cursor?)` | The log records the services sent over OpenTelemetry, newest first: time, severity, service, message, traceId. |
| `vfs_traces_telemetry (kind: metrics)(name?, service?, q?, since?)` | Without `name`: the metric names (unit, kind, services); with `name`: its series per service (min, max, last, points). |

`since` is a duration (`15m` default, `1h`) or epoch milliseconds; traces are kept for about an hour. A service only
shows up once it sends OpenTelemetry spans (the starters do). Tracing off: `{ enabled: false, reason }`.

A typical session: "POST /api/orders returns 500" → `vfs_traces(status="failed", q="/api/orders")` →
`vfs_traces (view: get)(trace_id)` says *"orders-api could not reach PostgreSQL: relation \"order_items\" does not exist"* at
`services/orders-api/src/db.js:42` → fix the init script → `vfs_preview_control` → `vfs_api_send` → the request is ok.

## Data: read freely, write in two steps

Reads:

| Tool | Reads |
|---|---|
| `vfs_data` | Every store with status, size, the services using it and its objects. |
| `vfs_data(what="table", store, object, limit?, offset?, filter?, mongo_filter?, sort?)` | Rows of a PostgreSQL / MySQL / SQLite table, documents of a MongoDB collection. `filter`: `[{column, op, value}]`. |
| `vfs_data_query(language, query, max_rows?, store?)` | `sql` (`store`: postgres, mysql or sqlite), `mongo`, `cypher`, `redis`, `kafka`; always read only. |
| `vfs_data_query (mode: explain)(language, query, analyze?)` | The plan of a slow query. |
| `vfs_data(what="redis", key? \| pattern?)`, `vfs_data(what="s3", bucket?, prefix?, key?)`, `vfs_data(what="kafka", view, topic?)` | Keys, objects (text content up to 32 KB), topics, messages, partitions, consumer groups with lag. |
| `vfs_data_query (mode: snippets)` | The project's saved queries (`vfs_data_save_snippet` saves one; editors). |

Writes (editors): `vfs_data_preview_write(action, …)` → `{ preview_id, what, statements?, effects?, before?, check?, undo }`
→ the person agrees → `vfs_data_apply_write(preview_id, summary)` → `{ applied, change_id?, undo_until? }` →
`vfs_data_apply_write (action: undo)(change_id)` within 10 minutes if needed. A preview is valid 10 minutes, applies once, and only for the
person who made it.

| `action` | Arguments | Undo |
|---|---|---|
| `table_changes` | `changes: [{ op: insert\|update\|delete, table, schema?, key?, values? }]` (PostgreSQL, one transaction) | yes |
| `import_csv` | `table`, `csv` (header row = columns), `delimiter?` | yes |
| `mongo_insert`, `mongo_replace`, `mongo_delete` | `collection`, `doc`, `id` | yes |
| `import_json` | `collection`, `docs` | yes |
| `redis_set`, `redis_delete`, `redis_ttl` | `key` / `keys`, `value`, `type`, `ttl` | yes |
| `s3_put` | `bucket`, `key`, `content`, `encoding`, `content_type` | no |
| `s3_delete`, `s3_copy`, `s3_move` | `bucket`; `key` / `keys` (a key ending in `/` = that folder) / `prefix` (all under it, up to 10,000); copy/move: `from`→`to` key, or `to` = target folder, `to_bucket?` | yes, up to 500 MB kept aside (the preview says when not) |
| `kafka_produce`, `kafka_create_topic`, `kafka_delete_topic`, `kafka_reset_group`, `kafka_delete_group` | `topic`, `value`, `group`, `to`, … | no |
| `query_write` | `language`, `query` (when no row-level action fits; the preview shows its plan) | no |

SQLite is read only here: change its `db/sqlite/*.sql` files instead.

### Restore points

- `vfs_data (what: restore_points)` (viewer): newest first; `kind` auto (hourly: last 24 hourly and 7 daily kept), manual
  (saved, kept until deleted), pre-change (taken before a destructive Data tab write or `vfs_data_apply_write`; their
  answers carry `restore_point`), backup (made from the admin's nightly backup in Mia-Platform's Data tab). With
  `restore_point_id`: its stores, tables / collections / keys / buckets with counts, and skipped stores with why.
- `vfs_data_restore (action: save)(name, summary)` (editor).
- `vfs_data_restore(restore_point_id, stores?, confirm, summary)` (editor): only after the person's explicit go-ahead;
  `confirm` is the project's name. The answer lists each store restored or not, the "Before restoring" point (to undo)
  and the services restarted. In Mia-Platform: the Data tab's Restore points (`sandbox_open_project(action="flow", tab="data")`).

## API: try an endpoint

| Tool | Use it for |
|---|---|
| `vfs_api(service?)` | Each service's endpoints: method, path, params, body, required auth (`user`, `role:admin`), file and line. |
| `vfs_api (action: users)(service)` | The app's own accounts (from `vfs_scaffold_auth`). |
| `vfs_api (action: create_test_user)(service, role?)` | A test account Mia-Platform signs in as (its password never leaves Mia-Platform). Editors. |
| `vfs_api_send(service, method?, path, query?, headers?, body?, as?)` | One request through the preview: `status`, `headers`, `body` (16 KB), `ms`, the service's `logs` while it ran, and what was `sent` (secrets masked). |

`as`: `{kind: "visitor"}` (default), `{kind: "user", user_id}`, `{kind: "token", header_name?, header_value}`. The service
must be running (`vfs_get_preview_url`). Viewers can send GET, HEAD and OPTIONS only.

## MCP: try the app's own MCP server

| Tool | Use it for |
|---|---|
| `vfs_mcp_servers(service?)` | The MCP servers the services expose: path, transport, SDK, file and line, whether the service runs. |
| `vfs_mcp_call(service, path?, transport?, method?, name?, arguments?, uri?, as?)` | `list` (default: tools, resources, prompts with schemas), `tools/call` (editors), `resources/read`, `prompts/get`, through the preview. `as` as for `vfs_api_send`. |

When the server needs a sign-in, the `mcp_auth` error carries `signIn` (the options) and a `hint` that says how to retry:
for a shared token the code checks (e.g. `MCP_TOKEN`), set it with `vfs_env_set(secret: true, any long random value)`,
restart the service, then retry with `as: {kind: "token", header_name, header_value}`; or ask the person for a token; or
`as: {kind: "user", user_id}` (`vfs_api (action: users)`). OAuth sign-in and "Use my Mia-Platform sign-in" run only in Mia-Platform's MCP tab
(`flow_url`): send the person there. Never put a token in the code.

## Quality: check before publishing

| Tool | Use it for |
|---|---|
| `vfs_quality` | Each check's health (see the check ids below), the `readiness` items (what breaks outside the preview: `title`, `where`, `why`, `fix`, `blocks`), the gate (`blocked`, the `blocking` rules with their detail and `why`, the `unknown` ones not checked yet, `stale` when the code changed since) and the last run. |
| `vfs_quality_run(summary, checks?, before_publish?, services?, failed_tests_only?, start_services?, wait_seconds?)` | Starts a run in the background and answers `run_id` at once (or the result, with `wait_seconds`, when it ends within it). `before_publish`: the checks the project runs before Publish. `start_services`: start the stopped services the tests need, stop them after (`state: starting_services` first). Editors. `busy`: a run is already going (its `run_id`). |
| `vfs_quality (view: status)(run_id?, wait_seconds?)` | While it runs: `done: false`, each check `queued` / `running` / `done`, `checks_done` of `total`, `left`, `eta_seconds`. Once done (`done: true`): each check's status, `failing_checks`, the gate, `started_services`. `wait_seconds` (100 s max) answers as soon as the run ends. |
| `vfs_quality(view="results", check?, framework?, status?, severity?, file?, service?, blocking_only?, include_ignored?, offset?, limit?)` | The findings, worst first: `severity`, `rule`, `message`, `location` (`file:line`), `fix` when known, `blocks_publish`. Paged: `limit` up to 200, `next_offset`. `check="provenance"`: the signed releases; `check="compliance"`: the controls and their evidence. |
| `vfs_quality (view: package)(name, version?, ecosystem?, packages?)` | Package info before installing (`ecosystem` npm or pypi, `packages` to compare up to 20): its licence as declared and as its files ship it (`mismatch`), whether the allow list accepts it (`allowed`), its known vulnerabilities (CVE ids, `fixed_in`). |
| `vfs_quality (view: sbom)(format?, ecosystem?, service?, q?, offset?, limit?)` | Components by ecosystem and licence, a page of them, and `download`: the full CycloneDX 1.5 or SPDX 2.3 file from the Quality tab in Mia-Platform. |
| `vfs_quality_settings(action?, summary?, settings?, ignore?, index?)` | `get` (default, anyone): `.flow/quality.yaml`, what runs on change / before Publish (`when`), what blocks (`gate`), the licence allow list, the ignore rules with their `index`. Editors, with `summary`: `set` (merge only the parts given), `recommended`, `add_ignore` (`{what, reason, until}`, `check?`, `path?`), `remove_ignore(index)`. |

Check ids: `tests`, `lint`, `secrets`, `security`, `vulnerabilities`, `dependencies`, `sbom`, `readiness` (production
readiness: a missing Dockerfile warns; an API address built from the preview path blocks), `codeStats` (lines per language
and service, complexity, duplication, TODOs; info only, never blocks), `privacy` (personal-data fields in code, in logs,
in Postgres/Mongo column names, no delete or retention; field names only, never values), `apiContract` (each service's
OpenAPI or code routes against the last published snapshot: removed endpoints, changed methods, new required params,
removed response fields = breaking; endpoints without login as a hint), `performance` (bundle size of web services,
p50/p95 per route from Traces, budgets) and `accessibility` (axe-core in the person's browser on the running preview:
no tool runs it; they press "Run all checks" in Mia-Platform's Quality tab, then `vfs_quality(view="results", check="accessibility")` reads
it). Blocking by default: critical vulnerabilities, high ones with a fix open over 7 days, failing tests, coverage under 70%,
live secrets, lint errors, licences not allowed, and readiness items that break production. Off by default (warn only):
accessibility, bundle and p95 budgets, personal data in logs, breaking API changes. No lockfile: dependencies say which
services lack one and vulnerabilities/SBOM say "nothing to check" (their gate rules are unknown, never a pass): add the
lockfile (`vfs_quality_run` action `lockfiles`) rather than ignoring it.

Missing checks are gaps, never passes: `vfs_quality (view: status)` and `vfs_quality` list them under `missing` (`kind`
`tests` | `coverage` | `lint` | `vulnerabilities`, `service`, `fix`, `blocks_publish`). No tests in a service with code, or
tests Mia-Platform cannot run, fails "Any failing test"; no coverage report fails the coverage rule (when those rules are on); every
gap keeps the score under 100%. Add what is missing. Only a person waives a gap, with a reason, in Mia-Platform's Quality settings
(`waived` then lists it); never write a waiver yourself.

Proof (`vfs_quality(view="results", check=…)`, also summarised in `vfs_quality`):
- `provenance`: every Publish (Console delivery, Git push, release zip) as a signed in-toto / SLSA v1 provenance
  statement: the commit of each service, the release's file tree digest and SBOM digest, the Quality run and gate result
  (with the owner's override), who published, when, where, Console image digests or `pending`; `verified` per release and
  the public key (`key`). Off by default, the gate rule "a release must have provenance" blocks when nothing can sign or
  the last attestation no longer verifies.
- `compliance` (`framework`: `asvs` | `iso27001`, `status`: `evidenced` | `failing` | `no_evidence` | `not_covered`): the
  OWASP ASVS 4.0.3 and ISO/IEC 27001:2022 Annex A controls, the Quality evidence that helps with each (`partial` when
  Mia-Platform can only partly evidence it) and links to the runs and attestations. It is evidence for an assessment, never a
  certification: never say the project is compliant or certified.

`severity` filters at least that bad (`high` gives critical and high). An ignore rule needs a reason and an end date within
a year; it hides matching findings (`include_ignored=true` shows them, marked) until then. Publishing past a blocked gate
(an override) is not a tool: only the project owner does it, in Mia-Platform's Quality tab, with a written reason. Quality off in
the sandbox: `code: "disabled"`.

A typical session: `vfs_quality_run(before_publish=true, start_services=true)` → `vfs_quality (view: status)(wait_seconds=90)` until `done`: blocked by
*"Critical vulnerability: axios 0.21.1 (CVE-…), fixed in 0.21.2"* and a failing test → `vfs_quality(view="results", blocking_only=true)`
→ bump axios in `services/api/package.json`, fix the test → run again → the gate passes.

## Configuration: variables, secrets, scheduled jobs; External Services (Mail)

| Tool | Use it for |
|---|---|
| `vfs_env_list(service?)` | Per service: `variables` (`name`, and `value` for editors), `secrets` (`name`, `set`: names only, never a value), `secrets_missing` (declared, not set yet), `needs_restart` (the running process has the old environment; null: not started since the sandbox woke). |
| `vfs_env_set(service, name, value, secret?, summary)` | A variable (`secret: false`, default; written to `services/<svc>/.flow/env.json`, a commit) or a secret (`secret: true`; encrypted in the sandbox, never in git, never returned). Answers `kind`, `changed`, `needs_restart`, `use_in_code`. Names: capital letters, digits and `_`; not `PORT`, `HOST`, `PATH`, `NODE_OPTIONS`, `OTEL_*`. Editors. |
| `vfs_env_set (action: set_file)(service, name, content?, encoding?, file_name?, env_name?, mount_path?, provides?, summary)` | A file secret (at most 64 KB; `encoding: "base64"` for binary files): `NAME` (and `env_name`) hold the path of a private read-only file, never its content. `mount_path` only when the framework needs a fixed path. `provides`: the path in the service folder this file stands for, when a compose file bind-mounts a file the project lacks (from `vfs_runnables` `missing_mounts`); ending in `/` for one file of a mounted folder; `""` clears it. The answer lists `mounted_at`. Write-only, never in git. Editors. |
| `vfs_env_set (action: delete)(service, name, summary)` | Removes a variable or a secret. Editors. |
| `vfs_jobs(service?)` | Each job: `schedule` and `describe` ("at 03:00 every day"), `timezone`, `command` or `method` + `path`, `nextRunAt`, `last_run` (`status`: ok, failed, timeout, skipped; `message`), `running`. |
| `vfs_jobs (action: set)(service, action, job?, name?, summary)` | `upsert` a job `{name, schedule, timezone?, command | path (+ method), timeoutSeconds?, enabled?, description?}` in `.flow/jobs.json`, or `delete` one by `name`. At most 20 per service. Editors. |
| `vfs_jobs (action: run)(service, name, wait?)` | Runs it now (the service is started if needed). `wait: true` (jobs with a timeout up to 120 s): the result and the end of its log, the service's secrets shown as `[secret NAME]`. Editors. |
| `vfs_mail_list(id?, status?)` | The relay (`mode`: `relay` through the organisation's SMTP, `outbox` when there is none; `from`, `allowed_domains`, `daily_limit`, `used_today`), the messages (`sent`, `captured` in the Outbox, `refused` with `reason`, `failed`) and `how_to_send`; with `id`, one message's text (editors). |

Cron: 5 fields, minute hour day-of-month month day-of-week (`*/15 * * * *`, `0 3 * * *`, `0 9 * * 1-5`), or `@hourly`,
`@daily`, `@weekly`, `@monthly`. A command job runs `sh -c` in the service folder with its environment (variables,
secrets, mail relay); a path job calls the running service on its own port. Jobs run only while the sandbox is awake:
a sleeping sandbox runs nothing, and missed times are not run later. The last 20 runs of each job are kept.

Mail environment of every service: `SMTP_HOST` (127.0.0.1), `SMTP_PORT`, `SMTP_SECURE=false`, `SMTP_USER`,
`SMTP_PASSWORD` (also `SMTP_PASS`), `SMTP_URL`, `FLOW_MAIL_FROM`. The relay requires SMTP AUTH with `SMTP_USER` and
`SMTP_PASSWORD`: a client that does not log in is refused (530 "Authentication required"). The From is always the
organisation's; recipients: the person and the organisation's domains; a daily limit per sandbox (100 by default). Every
message is in the project's Activity (who and how many, never the content) and in Mia-Platform's External Services tab (Mail; CRMs, messaging systems and external APIs are coming).

```js
const nodemailer = require('nodemailer')

const mailer = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: Number(process.env.SMTP_PORT),
  secure: false,
  auth: { user: process.env.SMTP_USER, pass: 'YOUR_SMTP_PASSWORD' }, // required by the relay
})

await mailer.sendMail({ from: process.env.FLOW_MAIL_FROM, to, subject, text })
```

`YOUR_SMTP_PASSWORD` stands for the service's variable `SMTP_PASSWORD`. Load the real key from an environment variable. Never write it out or ask for it in chat.

In a delivery to Console Next the variables and jobs go along (jobs as Kubernetes CronJobs); secrets never do: they
are listed as values to provide in the target environment.

## Apps: how services run, compose files, Dockerfiles

| Tool | Use it for |
|---|---|
| `vfs_how_it_runs(action="list", service?)` | Per service: `builders` (`id`, `kind`, `options` with `value`/`command`, `needs_docker`), `recommended`, `in_use` (`id`, `option`, `port`, `summary`, `saved`) and `service_json`; `docker` says whether Docker is on. Viewers too. |
| `vfs_how_it_runs(action="set", service, builder, option?, port?)` / `custom={start, port?, install?, build?}` / `stack=true`, `restart?` | Writes the service's `.flow/service.json` as Mia-Platform's picker does (other keys kept). Errors in the picker's words: one line, at most 500 characters, a port 1-65535, `no_docker`. Editors. |
| `vfs_runnables(action="list")` | Each service's `files` (`path`, `kind`, `state` found / pinned / ignored, `compose_services`, `problems`, `warnings`, `missing_mounts` with a ready-made `vfs_env_set (action: set_file) … provides` call, `runner_name`, `entry`), `outside` (compose files Mia-Platform does not run where they are), `choices`, `default_app`. Viewers too. |
| `vfs_runnables(action="pin" \| "unpin" \| "ignore" \| "unignore", path)` | Saves the choice in `.flow/project.json` `runnables`. Editors. |
| `vfs_runnables(action="start" \| "stop", path, compose_service?)` | A pinned file's own session (`<service>--<kind>-<file>`), or one service of a running compose app. Needs "Docker in the sandbox"; refused while it has `problems`. Editors. |
| `vfs_runnables(action="status" \| "logs", path, compose_service?, tail?)` | The session's state and each compose service's state and the entry point; one compose service's last lines (`tail` up to 1000), else the session's recent output. Viewers too. |
| `vfs_runnables(action="set_entry", path, entry={service, port} \| null)` | The compose service the preview opens; next start. Editors. |
| `vfs_runnables(action="set_default_app", service \| path \| clear)` | What "Open app" opens first: a service, a pinned file, or Mia-Platform's own guess. Editors. |
| `vfs_image_services(action="catalog")` | Services that run a container image (RabbitMQ, OpenSearch, NATS, MySQL, any image) and whether Docker is on. Viewers too. |
| `vfs_image_services(action="add", name, from? \| image, port?, protocol?, ports?, env?, args?, volume?, memory?)` | Creates `services/<name>` running that image (digest pinned; no port: a worker). Needs "Docker in the sandbox". The other services read `<NAME>_HOST` / `<NAME>_PORT`. Editors. |

## Publish, Console Next and builds for phones

The Quality gate applies to every publish below. Publishing is for editors; promote, approve and rollback are decided
by Console Next's permissions.

| Tool | Use it for |
|---|---|
| `vfs_publish_info` | Where the project can go besides Console: Git with the person's connected accounts, the organization's image registry, GitOps. |
| `vfs_publish_info (view: deploy_files)(what?, environments?, path?)` | The deployment files Mia-Platform generates (`chart`, `compose`, `gitops`, `summary`): the list, or one file with `path`. |
| `vfs_publish_git(repo_url? \| create, branch?, new_branch?, merge_request?, message?, account?, include_deploy?)` | Pushes the code (no secrets, dependencies or brain) and `deploy/` to a new or existing repository with the person's account, optionally on a new branch with a merge request. |
| `vfs_publish_git (layout: gitops)(...same as vfs_publish_git, environments?)` | Pushes the GitOps layout (Helm chart, values per environment, Argo CD and Flux files; no source code). |
| `vfs_publish_images(services?, platforms?, tag?, chart?)` → `vfs_publish_info (view: images_status)(run_id?)` | Builds, signs (SBOM, provenance) and pushes each service's image and the Helm chart to the organization's registry; answers a run at once, then poll its status. |
| `vfs_publish_info (view: releases)` | What was published besides Console, newest first: image digests, charts, Git and GitOps pushes. |
| `vfs_console(services?)` | Delivers to Console Next as the person (Publish › Mia-Platform Console): lockfiles, delivery, then waits (about 50 s) for the result: `state`, `version`, `review_url`, `first_environment`, `secrets_to_provide`, `registries_without_credential`. `done: false`: call again. Refused codes: `editor_only`, `quality_gate_blocked` (`blocking`), `lockfiles_failed`, `not_accepted` (Console Next does not take the sign-in: a Mia-Platform admin's setting). |
| `vfs_publish_info (view: console)` | The project in Console Next: `state`, environments (version, status, health, pending approval), the last releases, `approvals_waiting`. `delivered: false` before the first delivery. |
| `vfs_console (action: promote)(version, environment, reason?)` | Deploys a version to an environment (`reason` is the release title). `waiting_for_approval` with `approval_id` and `required` when it waits. |
| `vfs_console (action: approve \| reject)(approval_id, reason)` | Decides an approval of this project's Console Next Project (`reason` needed to reject). `forbidden`: Console Next does not let this person decide it. |
| `vfs_console (action: rollback)(environment, version?, reason?)` | Without `version`: the versions it can go back to (`candidates`), nothing changes. With `version` and `reason`: the rollback (it may wait for approval). |
| `vfs_device_build(service?)` | The project's mobile apps (React Native / Expo, Flutter), whether builds are possible, who builds each platform, the latest builds. |
| `vfs_device_build (action: start)(service, platform, variant?, provider?, submit?, codemagic?)` → `vfs_device_build (action: status)(buildId, logTail?)` | An Android (APK; `release` also the app bundle) or iOS (Expo EAS or Codemagic, with the person's own token) build; then its status, files and log. `vfs_device_build (action: cancel)(buildId)` stops one. |

## FinOps: what the project costs

One read tool, viewers too; a plan that hides the FinOps tab hides it. The same numbers as Mia-Platform's FinOps tab, from the
prices and assumptions the person's Mia-Platform admin set. Every figure is an **estimate** except what each service uses in Mia-Platform
now (measured); say so when you quote one, with the currency the answer gives.

| Call | What it answers |
|---|---|
| `vfs_finops` | The summary: credits an hour and for the period while what runs now keeps running (with the plan's credit rates; none when billing is off), AI (not measured per project yet), the production estimate and its cost per 1,000 requests. |
| `vfs_finops (view: services)` | Per service: CPU and memory now, its credits; its size, replicas and cost in production, sized from its usage in Mia-Platform or the default size when it is not running. |
| `vfs_finops (view: production)` | The estimate's components (services, one managed datastore per store, network, the app's own AI calls), by category, the What if scenarios (today, launch, big) and the assumptions behind them. |
| `vfs_finops (view: ai)` | What is known of AI costs: per project nothing yet; the app's own AI calls in production when given `ai_calls_per_request` and `ai_price_per_call` (nothing is assumed). |

Choices, each optional (the admin's defaults otherwise): `period` (`hour`, `day`, `week`, `month` (default), `year`),
`runtime` (`kubernetes`, `cloudrun`, `fargate`), `region`, `scenario`, `requests_per_day`, `min_replicas`, `max_replicas`,
`busy_hours`, `hours_per_day` (how long the services run in Mia-Platform each day, 8 by default). Compare runtimes or traffic by
calling it again with another choice; never compute a cost yourself.

## Messages and your sandbox

- `vfs_messages (action: send)(to="everyone" | <member email>, text, path?, line?)`: a message in Mia-Platform's Messages from the person
  you act for, shown as "<your tool> for <person>"; at most 2000 characters; a direct message and `@name` mentions notify.
  Viewers too. Not for AI agents (`vfs_notes (action: leave)`).
- `sandbox_manage(action="status" | "restart" | "sleep" | "clear_caches" | "kg_reset" | "kg_off")`: the person's own
  sandbox, when they ask; a few of each an hour; restart, sleep and the `kg_*` restarts cut your connection (the next call
  reconnects). `kg_reset` sets every Knowledge Graph index aside (reindex from the tab), `kg_off` starts without it. No delete: the person does it in
  Mia-Platform › Settings › Sandbox.

## Links to Mia-Platform

`flow_url` in the answers, or `sandbox_open_project(action="flow", tab)` with `tab` = `data`, `api`, `mcp`, `traces` (+ `trace`),
`finops`, `quality`, `config`, `mail`, `terminal`, `changes`, `activity`, `sessions`. The person needs access to Mia-Platform itself to open them.
