# How a service runs: builders, Compose, Dockerfiles

Part of the Mia-Platform rules, read when the task needs it.

## How a service runs: builders, compose files and Dockerfiles

Use the tools, never a hand-written `.flow/service.json` or `.flow/project.json`: they write them exactly as Mia-Platform's Apps
tab does, so the person sees the same choice there.

- **`vfs_how_it_runs`** (how a service starts). `action="list"` (optionally `service`) shows the builders found (the
  detected stack, npm scripts, Python files, Makefile targets, each Dockerfile and compose file), the `recommended` one and
  the one `in_use`. When the preview says "No supported stack detected", or the person wants another start:
  `action="set", service, builder=<id from list>, option=<script or target>` (`port` when the app ignores `PORT`), or
  `custom={start, port?, install?, build?}` (one line each), or `stack=true` (back to the detected stack). Pass
  `restart=true` to apply it now. A Dockerfile or compose builder needs the plan's "Docker in the sandbox".
- **Dev or compiled** (the run mode, `vfs_how_it_runs` `action="set", service, mode`): `dev` runs the stack's dev server
  (hot reload: use it while iterating); `compiled` builds once with the preview base path and serves the build (a front end:
  static files with SPA fallback and cache headers, rebuilt after each change; a backend: its production build and start).
  Pick `compiled` for an app real people or phones use (fast load, no dev-server reloads or duplicate React); `custom` runs
  your own `build` and `start` (the start must listen on `$PORT`; `BASE_PATH` and `PUBLIC_URL` are set). After `set`, read
  `action="build_log"`, then open the preview; `action="rebuild"` builds again. `list` says which mode runs now.
- **`vfs_runnables`** (the Dockerfiles and compose files found inside services, Apps › "Found in this service").
  `list` shows each file (`found`, `pinned`, `ignored`), its compose services, `problems` that stop a start (a bind-mounted
  file the project lacks: provide it as a file secret from `missing_mounts`, see [configuration](configuration.md)) and `warnings`, plus compose files outside `services/` (`outside`, which Mia-Platform does
  not run) and the default app. `pin` makes a file an app of its own (`runner_name` `<service>--<kind>-<file>`), `ignore`
  hides it (`unpin`, `unignore` undo). For a pinned file: `start`, `stop`, `status` (the session and each compose
  service's state), `logs` (`compose_service` and `tail` for one compose service's own lines), `set_entry`
  (`entry={service, port}`: which compose service the preview opens; it applies at the next start), and
  `set_default_app` (`path`, or `service`, or `clear=true`: what "Open app" opens first).
- **Never start containers with `docker compose up` or `docker run` in `vfs_bash`**: they belong to no Mia-Platform service, Apps
  does not list them with one, nothing restarts them with the project, and Mia-Platform stops them after 30 minutes with no
  service of the project running. Pin the file with `vfs_runnables` (or make it the service with `vfs_how_it_runs`) and
  start it with `vfs_get_preview_url`; `docker ps`, `docker logs` and `docker compose down` in `vfs_bash` are fine.
- Reading needs viewer access; every change, start and stop needs editor. Details: [references/project-tabs.md](references/project-tabs.md).

## A server and a front end in one folder

One service folder is one process and one preview. When a project keeps a server and a front end together (a monorepo)
and the user does not want to split it into two services:

1. **It has a `docker-compose.yml` that builds the app** (a service with `build:`): leave it. Mia-Platform runs
   `docker compose up --build` as the service and previews the host port the entry service publishes. It needs the plan's
   "Docker in the sandbox"; say so if the preview says Docker is off. To choose the entry point write
   `.flow/service.json` with `{ "run": "compose", "entry": "<compose service>" }`; `{ "run": "docker", "port": <container
   port> }` builds and runs the service's own Dockerfile instead; `{ "run": "stack", "start": "<command>" }` runs it without
   Docker whatever compose files are there. Make these choices with `vfs_how_it_runs` (`builder="compose:<file>"`,
   `"dockerfile:<file>"`, a custom command or `stack=true`) rather than editing the file by hand.
2. **No compose file:** make the server serve the built front end, so there is one process on one port: build the
   front end (`npm run build`, into `dist`) as part of the service's `.flow/service.json` `build`/`install`, and mount
   that folder as static files in the server (FastAPI `StaticFiles`, Express `express.static`) with the API under `/api`.
   Say which command rebuilds the front end after an edit.

Splitting into `services/<server>` and `services/<web>` (the web one proxying `/api` to `BACKEND_URL`) is still the
smoother choice for development: only suggest it, never do it unasked.

## A Docker Compose app for the whole project

Asked to "create a docker compose" that runs several services together (the API, the front end, a gateway, a database):

- **It is a service of its own:** `services/<name>/compose.yaml`, e.g. `services/stack/compose.yaml`. Name the file
  `compose.yaml` or `docker-compose.yml`.
- **Its build contexts point at the sibling services:** `build: ../api`, `build: ../web`; volumes the same way
  (`../api/db/init:/docker-entrypoint-initdb.d`). Never copy their code into the stack. Mia-Platform pulls those sibling folders
  when it runs the stack; paths outside the project are refused.
- **Files only the stack uses** (a gateway's `Dockerfile`, its `nginx.conf`) live in its folder:
  `services/stack/gateway/Dockerfile`, `build: ./gateway`.
- **Never** in `brain/` (docs and memory, never run), at the project root, or in a root `docker/` or `deploy/` folder:
  Mia-Platform does not run it there (Apps then offers "Move to services/<name>").
- **The project's other services reach its compose services** at `<STACK>_<SERVICE>_URL` (also `_HOST`, `_PORT`; the
  service's first port), e.g. `STACK_CRUD_SERVICE_URL`; `vfs_runnables` lists each one's `env`. Inside the stack they
  use the compose service name (`http://crud-service:3000`).
- A bind-mounted folder the project lacks (git keeps no empty folder) is made, empty, at start; add a `.gitkeep` to keep it.
- With only `image:` services, or another file name (`stack-local.yml`), make it the service's builder:
  `vfs_how_it_runs(action="set", service="stack", builder="compose:stack-local.yml")` (it writes
  `{ "run": "compose", "compose": "stack-local.yml" }` in `services/stack/.flow/service.json`).
- A compose file that is only a dev helper for one service (its database, a mock) may live inside that service, e.g.
  `services/api/.dev/docker-compose.yml`: Apps shows it under "Found in this service", to pin or ignore
  (`vfs_runnables(action="pin" | "ignore", path=…)`).

It needs the plan's "Docker in the sandbox". Start it like any service: `vfs_get_preview_url(service_name="services/stack")`.
