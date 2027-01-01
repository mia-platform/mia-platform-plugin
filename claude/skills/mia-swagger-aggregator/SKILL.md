---
name: mia-swagger-aggregator
description: "Load when the person wants to merge the OpenAPI / Swagger documents of several services into one, or to run the Mia-Platform Swagger Aggregator (swagger-aggregator, API Documentation Aggregator, API Portal backend, Documentation Portal) in the Mia-Platform sandbox or deliver it to Console Next; trigger words: swagger-aggregator, swagger-aggregator.json, CONFIG_FILE_PATH, MERGE_STRATEGY, subswaggers, baseSwagger, transformPaths, /openapi/v3/json, /swagger/json, nexus.mia-platform.eu/core/swagger-aggregator."
---

# Mia-Platform Swagger Aggregator

## 1. What it is, when to use it

The Swagger Aggregator is a Mia-Platform plugin (Node.js, Fastify/lc39). It downloads (or reads from files) the
OpenAPI documents of the services listed in its configuration, applies a prefix to each one's paths, filters and renames
paths, and merges everything into **one** document. It serves that document as Swagger 2.0, OpenAPI 3.0 or 3.1 (JSON or
YAML), and since 3.7.0 it also serves the **API Portal** UI at `/swagger/`. Inputs may be OpenAPI 2.0, 3.0 or 3.1.

Use it when:
- the project has two or more HTTP services and the person wants one API reference, one "Try it out" page, or one
  document to hand to API consumers or an API gateway;
- the paths seen by clients differ from the services' own paths (a gateway adds `/orders`, `/v1`): the per-service
  `prefix` and `transformPaths` make the merged document match what clients really call;
- the person wants filtered views (public vs internal, by tag): `includePaths`/`excludePaths` and `subswaggers`.

Do not use it when there is only one service: that service already serves its own OpenAPI (Fastify `@fastify/swagger`
at `/documentation/json`, FastAPI `/openapi.json`, springdoc `/v3/api-docs`); point clients there and use Mia-Platform's API tab.
It is not a gateway: it documents routes, it does not proxy calls.

## 2. Configuration

One configuration file (JSON, or a JS file with `module.exports = {…}` as in the docs), path given by the
environment variable `CONFIG_FILE_PATH`. An invalid file stops the service from starting correctly; validate it
against the docs' JSON schema first. Full key reference, the schema rules and longer examples:
**read [references/configuration.md](references/configuration.md) whenever you write or change the file.**

Top-level keys (from the docs):

| Key | Required | Meaning |
|---|---|---|
| `title`, `version` | yes | `info.title` / `info.version` of the merged document |
| `description` or `descriptionMarkdownFilePath` | one of the two | text, or a Markdown file path (shown in the UI) |
| `services` | yes | array of sources, see below |
| `baseSwagger` | yes | first-level fields of the merged document; the schema requires `baseSwagger.swagger` (e.g. `"2.0"`) |
| `prefix` | no | prepended to every path of every service; must start with `/` |
| `subswaggers` | no | named filtered views, `{"/<name>.json": {name, expression, tagName?}}` |
| `securityInfo` | no | in the schema; not described in the docs |
| `apiPortalConfig` | no | API Portal `apiPrefix`, `logoUrl`, `faviconUrl`, `oauthConfig` (3.9.0+) |

Each `services[]` item:
- `{"type": "url", "url": "http://orders:3000/documentation/json", "prefix": "/orders"}` (required: `type`, `url`, `prefix`), or
- `{"type": "file", "path": "/home/node/app/specs/orders.json", "prefix": "/orders"}` (required: `type`, `path`, `prefix`).
- Optional on both: `includePaths` / `excludePaths` (arrays of `{path, verb?}`, verbs lowercase: `get`, `post`, …) and
  `transformPaths` (`{"/oldPath": [{path, tags?, verbsToTransform?}]}`). `prefix: "/"` adds no prefix.
- There is no per-service `tags` key: custom tags are set through `transformPaths[...].tags`.

Environment variables (from the docs, plus the two lc39 ones the Marketplace item sets):

| Name | Default | Meaning |
|---|---|---|
| `CONFIG_FILE_PATH` | none, required | path of the configuration file |
| `HTTP_PORT` | Marketplace item sets `3000` | port the service listens on |
| `LOG_LEVEL` | | `info`, `debug`, … |
| `MERGE_STRATEGY` | `THROWS` | `THROWS` or `FIRST` |
| `TRUSTED_PROXIES` | | trusted proxy IPs (Marketplace: `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16`) |
| `TIMEOUT_CHECKUP_PROBE_DEPENDENCIES_IN_SECOND` | 10 | timeout of the dependency check (`/-/check-up`) |
| `CONCURRENT_REQUEST_LIMIT` | 10 (changelog 3.4.9) | parallel downloads of service documents |
| `PREVENT_REQUEST_BODY_CONFLICTS` | `false` | stop `requestBodies` aggregation when converting Swagger 2 to OpenAPI 3 |

Endpoints it serves:
- `GET /swagger/json`, `/openapi/v3/json`, `/openapi/v3-1/json`: the merged document as Swagger 2.0 / OpenAPI 3.0 / 3.1.
  Replace `json` with `yaml` for YAML. Query `subswaggersInDescription=false` drops the sub-swagger links from the description.
  Lower versions are converted up; never down (asking `/swagger/json` drops services that are OpenAPI 3.x).
- `GET /swagger/subswaggers/`, `/openapi/v3/subswaggers/`, `/openapi/v3-1/subswaggers/`: list of sub-swaggers
  (`includeAll=false` hides "ALL"); `GET /openapi/v3/<name>.json` (and the other prefixes): one sub-swagger.
- `GET /swagger/`: the API Portal UI. `GET /ui-config`, `GET /api-portal/config`: the portal's own config.
- `GET /-/healthz`, `/-/ready` (lc39), `/-/check-up` (checks the services it depends on).

## 3. Minimal working example

A compose service folder `services/api-docs/` that merges two OpenAPI files, each served over HTTP by a tiny nginx
container. Replace those two nginx services with the real ones (a Fastify service's `/documentation/json`) once they
exist in the same compose. The complete files, plus a `type: "file"` variant that delivers to Console Next with no
edits: **read [references/example.md](references/example.md) before creating the folder.**

```yaml
# services/api-docs/compose.yaml
services:
  swagger-aggregator:            # publishes the port: the api Component in Console Next
    image: nexus.mia-platform.eu/core/swagger-aggregator:3.9.6
    ports: ["3000:3000"]
    environment:
      HTTP_PORT: "3000"
      LOG_LEVEL: info
      CONFIG_FILE_PATH: /home/node/app/configs/config.json
    volumes:
      - ./config/swagger-aggregator.json:/home/node/app/configs/config.json:ro
    depends_on: [orders-docs, catalog-docs]
  orders-docs:
    image: nginx:1.27-alpine
    volumes: ["./specs/orders.json:/usr/share/nginx/html/openapi.json:ro"]
  catalog-docs:
    image: nginx:1.27-alpine
    volumes: ["./specs/catalog.json:/usr/share/nginx/html/openapi.json:ro"]
```

```json
{
  "title": "Shop API",
  "description": "All the Shop services in one document.",
  "version": "1.0.0",
  "services": [
    { "type": "url", "url": "http://orders-docs/openapi.json", "prefix": "/orders" },
    { "type": "url", "url": "http://catalog-docs/openapi.json", "prefix": "/catalog" }
  ],
  "baseSwagger": { "swagger": "2.0", "consumes": ["application/json"], "produces": ["application/json"] }
}
```

## 4. Run it in the Mia-Platform sandbox

- Needs the plan's "Docker in the sandbox".
- Folder `services/api-docs/` with `compose.yaml`, `config/`, `specs/`. All services are `image:` only, so set the
  builder once: `vfs_how_it_runs(action="set", service="api-docs", builder="compose:compose.yaml")`.
- Entry point: `swagger-aggregator` is the only service that publishes a host port. If the preview opens another one:
  `vfs_runnables(action="set_entry", …, entry={service: "swagger-aggregator", port: 3000})`.
- **Image and tag**: `nexus.mia-platform.eu/core/swagger-aggregator:<version>`. Pin a version, never `latest`. The
  current one is the top entry of the changelog (3.9.6 on 2025-07-25; check
  https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/changelog). There is no public copy
  (not on ghcr.io/mia-platform, not on Docker Hub `miaplatform`); Nexus answers 401 without credentials.
- **Registry access**: the person adds their Mia-Platform Nexus account (customer credentials) in Mia-Platform › Features ›
  Connections, type Docker/OCI, host `nexus.mia-platform.eu`. In a shared project the OWNER's connections are used. An
  organisation pull account set by the Mia-Platform admin also works if one is configured. Without either the pull fails with 401.
- Config files live in the service folder and are bind-mounted read-only, one mount per file or folder
  (Console Next carries both as ConfigMaps). Inside the stack, services call each other by compose name (`http://orders-docs/…`).
- Other project services reach it at `API_DOCS_SWAGGER_AGGREGATOR_URL` (also `_HOST`, `_PORT`); `vfs_runnables` lists them.
- It needs no database, no secret and no Mia-Platform-managed store.
- Start: `vfs_get_preview_url(service_name="services/api-docs")`.
- Logs: `vfs_runnables(action="logs", …, compose_service="swagger-aggregator", tail=200)` or `vfs_preview_status` (view: logs).
  A config that fails the schema shows up here right at start.

## 5. Test it

With the preview link `<P>`:
- `GET <P>/openapi/v3/json`: the merged OpenAPI 3.0. Check `info.title`, and that `paths` holds `/orders/...` and
  `/catalog/...`. `GET <P>/openapi/v3-1/yaml` for 3.1 in YAML.
- `GET <P>/swagger/`: the API Portal page. Behind the preview's path prefix the page may load but fail to fetch its
  config; the JSON endpoints are what count.
- `GET <P>/-/healthz` → 200; `GET <P>/-/check-up` checks the services it depends on.
- Same calls from the agent: `vfs_api_send(service="services/api-docs", method="GET", path="/openapi/v3/json")`; it
  returns status, body and the aggregator's log lines.
- Quick check with jq: `curl -s <P>/openapi/v3/json | jq '.paths | keys'`.
- Not documented yet: whether Mia-Platform's API tab (`vfs_api`) lists the endpoints of the merged document. If the person
  wants them there, check `vfs_api` output; otherwise give them the `/openapi/v3/json` link to import in their tool.
- No traces or data: it has no store, so nothing in Data › In Docker except data stores you add for other services.

## 6. Deliver to Console Next (Publish → Mia-Platform Console)

The folder has no Dockerfile and no `build:`, and its compose file runs two or more images, so Console Next delivers
it **as a whole stack** (its decision 29): one Component per compose service. `swagger-aggregator` (it publishes a
port) → an `api` Component; the nginx spec servers (`expose:` only) → `worker` Components; the config files and the
spec files mounted into them → ConfigMaps (text, 256 KiB a file, 512 KiB a folder, from anywhere in the project).
Compose service names in env values, commands and mounted files (`http://orders-docs/openapi.json` in the
aggregator's config) are rewritten to the Kubernetes Service names, ports unchanged. Everything delivered, rewritten
or left out is listed in the hand-off review.

What to do:
- **Registry**: the image is on `nexus.mia-platform.eu`: add an OCI registry Credential for that host in Console Next
  (the deploy writes the pull Secret `registry-nexus.mia-platform.eu` from it; without it the deploy stops and says so).
- **Real services' docs**: in the target environment the specs usually come from the real services, not from the nginx
  stand-ins: change the `url`s to their Service names (e.g. `http://orders/documentation/json`) and drop the stand-ins,
  or keep the `type: "file"` variant shown in [references/example.md](references/example.md).
- **Exposure**: in Mia-Platform Console the portal is reached through gateway endpoints with rewrites
  (`/documentations/api-portal` → `/swagger`, `/api/openapi` → `/openapi/v3-1`, `/api/openapi/raw` → `/`). Set the
  equivalent routes in the target environment's gateway.
- Option: Console Next's Catalog may hold the Marketplace item
  (`urn:mia-platform-catalog:marketplace.mia-platform.eu:v1:Plugin:swagger-aggregator`); an admin can make a Template
  from it (Templates › from a Catalog item). Check whether it is set up before suggesting it.

## 7. Common errors

| Symptom | Cause and fix |
|---|---|
| `pull access denied` / 401 from `nexus.mia-platform.eu` | No Nexus credentials: add a Docker/OCI connection for `nexus.mia-platform.eu` (owner's account in a shared project). In Console Next: an OCI registry Credential for `nexus.mia-platform.eu`. |
| Container exits right after start | Missing `CONFIG_FILE_PATH`, file not mounted at that path, or the file fails the schema (`additionalProperties: false`: a typo such as `service` or `basePath` at top level; `baseSwagger` without `swagger`; a `prefix` not starting with `/`; neither `description` nor `descriptionMarkdownFilePath`). Read the logs. |
| A service's paths are missing / the request errors | Its doc URL is unreachable from the aggregator container (wrong compose name or port, `localhost`, service not up yet). Use the compose name, add `depends_on`, `curl` the URL from the logs; `/-/check-up` shows failing dependencies. |
| OpenAPI 3 services missing from `/swagger/json` | Versions are converted up only: ask `/openapi/v3/json` or `/openapi/v3-1/json`. |
| Error when merging, two services own the same path | Prefix collision: two services with `prefix: "/"` and the same paths, or the same prefix twice. Give each a distinct `prefix`, or exclude the duplicates with `excludePaths`. `MERGE_STRATEGY=FIRST` instead of `THROWS` keeps going (exact conflict rules are not documented: check the configuration page). |
| Duplicated `operationId` (clients/SDK generators complain) | The docs do not say the aggregator renames them. Fix at the source (unique `operationId` per service), or drop one route with `excludePaths`. |
| Conflicting `requestBodies` after Swagger 2 → OpenAPI 3 conversion | Set `PREVENT_REQUEST_BODY_CONFLICTS=true`. |
| Paths shown do not match what clients call | Fix `prefix` (root and per service) and `transformPaths` so they reproduce the gateway rewrites. |
| `includePaths` with `verb` hides more than expected | With `verb`, only the exact path + verb matches; without it, every sub-path matches. |
| Portal page blank in the preview | Path prefix of the preview; use the JSON endpoints, or try `apiPortalConfig.apiPrefix` (see the FAQ). |

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/overview ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/configuration ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/apis ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/changelog ,
https://docs.mia-platform.eu/docs/runtime-components/applications/api-documentation-aggregator/faqs
