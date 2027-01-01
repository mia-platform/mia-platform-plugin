---
name: mia-crud-service
description: Load when running, configuring, testing or delivering the Mia-Platform CRUD Service (crud-service, "CRUD", MongoDB REST API from JSON collection definitions) in a Mia-Platform sandbox, or when someone mentions collection definitions, COLLECTION_DEFINITION_FOLDER, VIEWS_DEFINITION_FOLDER, USER_ID_HEADER_KEY, MONGODB_URL, __STATE__, _q/_st query params, writable views or enableLookup.
---

# Mia-Platform CRUD Service

## 1. What it is, when to use it

The CRUD Service is a Mia-Platform plugin (open source, Apache 2) that exposes a REST API over MongoDB collections.
You describe each collection in a JSON file (its fields as JSON Schema, its indexes, its endpoint path). At start the
service creates the indexes and serves, for each collection, routes to list, read, count, export, insert, bulk insert,
patch, delete, import and change the state of documents. MongoDB views (aggregation pipelines) can be exposed too,
read-only or as "writable views".

Use it when the app needs plain data storage behind an HTTP API with validation, and the person wants the Mia-Platform
way (or will deliver to a Mia-Platform Console). Do not use it for business logic (write a service that calls it), for
SQL data, or when a starter stack with its own database is simpler for the person.

Every document gets default fields: `_id`, `creatorId`, `createdAt`, `updaterId`, `updatedAt`, `__STATE__`.
`__STATE__` is one of `PUBLIC`, `DRAFT`, `TRASH`, `DELETED`. **GET returns only `PUBLIC` documents by default**, and a
new document is `DRAFT` unless the collection's `defaultState` says otherwise.

## 2. Configuration

Two things configure it: environment variables, and one file per collection / per view.

Required environment variables (from the service's `envSchema.js`, v7):

| Name | Value |
|---|---|
| `MONGODB_URL` | MongoDB connection string, **with the database name** (`mongodb://…/crud`). |
| `COLLECTION_DEFINITION_FOLDER` | Absolute path of the folder with the collection files. Docs default `/home/node/app/collections`. |
| `USER_ID_HEADER_KEY` | Name of the request header that carries the user id; it fills `creatorId` / `updaterId`. |

Common optional ones: `VIEWS_DEFINITION_FOLDER` (folder with the view files; unset means no views), `CRUD_MAX_LIMIT`
(default 200), `CRUD_LIMIT_CONSTRAINT_ENABLED` (default true), `LOG_LEVEL`, `HTTP_PORT` (the image sets 3000),
`ENABLE_TRACING`, `ENABLE_STRICT_OUTPUT_VALIDATION`, `HELPERS_PREFIX` (default `/-/`), `OPEN_API_SPECIFICATION`
(`swagger` or `openapi`). Full table, encryption variables and names people expect but v7 does not read
(`USERID_HEADER_KEY`, `CLIENTTYPE_HEADER_KEY`, `BACKOFFICE_HEADER_KEY`, `USER_ID_DEFAULT`):
[references/env-vars.md](references/env-vars.md). Read it when setting anything beyond the three above.

Collection files: every `*.json` or `*.js` file in `COLLECTION_DEFINITION_FOLDER` is one collection, with `name`
(MongoDB collection), `endpointBasePath` (route prefix, e.g. `/books`), `schema` (JSON Schema of the document) or the
older `fields` array, `indexes`, and optional `defaultState`, `defaultSorting`, `tags`. Views: every file in
`VIEWS_DEFINITION_FOLDER` with `name`, `source`, `type: "view"`, `pipeline`, optional `enableLookup`; a view also needs a
collection file **with the same `name`** that gives its schema and endpoint. Field types, `required`, `nullable`, all
index kinds (normal, unique, TTL, geo, hash, text, `preserve_` names) and writable views:
[references/collections.md](references/collections.md). Read it before writing any collection or view file.

Keep collections and views in **two different folders**: the service loads every file of each folder as that kind.

## 3. Minimal working example

`services/crud/collections/books.json`:

```json
{
  "name": "books",
  "endpointBasePath": "/books",
  "defaultState": "PUBLIC",
  "schema": {
    "type": "object",
    "required": ["_id", "creatorId", "createdAt", "updaterId", "updatedAt", "__STATE__", "title"],
    "properties": {
      "_id": { "type": "string", "pattern": "^[a-fA-F0-9]{24}$", "__mia_configuration": { "type": "ObjectId" } },
      "creatorId": { "type": "string" },
      "createdAt": { "type": "string", "format": "date-time" },
      "updaterId": { "type": "string" },
      "updatedAt": { "type": "string", "format": "date-time" },
      "__STATE__": { "type": "string", "enum": ["PUBLIC", "DRAFT", "TRASH", "DELETED"] },
      "title": { "type": "string" },
      "author": { "type": "string", "nullable": true },
      "price": { "type": "number" }
    }
  },
  "indexes": [
    { "name": "_id", "type": "normal", "unique": true, "fields": [{ "name": "_id", "order": 1 }] },
    { "name": "titleUnique", "type": "normal", "unique": true, "fields": [{ "name": "title", "order": 1 }] }
  ]
}
```

`services/crud/compose.yaml` (Console Next delivers the whole stack, see section 6):

```yaml
services:
  crud-service:
    image: ghcr.io/mia-platform/crud-service:7.2.5
    ports:
      - "3000:3000"
    environment:
      HTTP_PORT: "3000"
      LOG_LEVEL: info
      MONGODB_URL: mongodb://root:YOUR_MONGO_PASSWORD@mongo:27017/crud?authSource=admin
      COLLECTION_DEFINITION_FOLDER: /home/node/app/collections
      USER_ID_HEADER_KEY: userid
      CRUD_MAX_LIMIT: "200"
    volumes:
      - ./collections/books.json:/home/node/app/collections/books.json:ro
    depends_on:
      mongo:
        condition: service_healthy
    restart: on-failure
  mongo:
    image: mongo:8.0
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: YOUR_MONGO_PASSWORD
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping')"]
      interval: 5s
      retries: 20
volumes:
  mongo-data:
```

In the file, write Compose's reference to the variable `MONGO_PASSWORD` in place of `YOUR_MONGO_PASSWORD`, never the
password itself. Load the real key from an environment variable. Never write it out or ask for it in chat.

No views here, so `VIEWS_DEFINITION_FOLDER` is not set: if it is set, the folder must exist in the container (the
service lists it at start and fails on a missing folder). With a view, add
`VIEWS_DEFINITION_FOLDER: /home/node/app/views`, mount its file
(`./views/books-cheap.json:/home/node/app/views/books-cheap.json:ro`) and add its matching collection file.

## 4. Run it in the Mia-Platform sandbox

It needs the plan's "Docker in the sandbox".

1. Write the files above in `services/crud/` (`compose.yaml`, `collections/*.json`, `views/*.json`).
2. Set the MongoDB password as a secret, never as a literal in the compose file:
   `vfs_env_set(service="crud", name="MONGO_PASSWORD", value=<generated>, secret=true, summary=…)`. Compose reads it from
   the variable `MONGO_PASSWORD`.
3. The compose file has only `image:` services, so set the builder once:
   `vfs_how_it_runs(action="set", service="crud", builder="compose:compose.yaml")`.
4. The preview opens the compose service that publishes a host port (`crud-service`, port 3000). If Mia-Platform picks another
   one: `vfs_runnables(action="set_entry", …, entry={service: "crud-service", port: 3000})`.
5. Start it: `vfs_get_preview_url(service_name="services/crud")`. Wait for `vfs_preview_status` → `healthy: true`.
6. Logs: `vfs_preview_status(view: logs)`, or `vfs_runnables(action="logs", compose_service="crud-service", tail=200)`
   (and `compose_service="mongo"` for the database). A good start logs the registered collections; a bad collection file
   logs `invalid collection definition` and the process exits.

**Image and tag.** Use the public `ghcr.io/mia-platform/crud-service` (no credentials). Pin an exact 7.x tag, never
`latest` or `main`: on 2026-11-05 the latest stable was `7.2.5` (`7.2.6-rc.*` and `7.3.0-rc.*` are release
candidates). Read the current version in the changelog
(https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/changelog, or CHANGELOG.md in
github.com/mia-platform/crud-service). Docker Hub `miaplatform/crud-service` has only `main` and rc tags; do not use it.
`nexus.mia-platform.eu/core/crud-service` is the Console's image: it needs a Mia-Platform Nexus account, added in Mia-Platform ›
Features › Connections as a Docker/OCI connection with host `nexus.mia-platform.eu` (in a shared project, the owner's).

**Other project services** reach it at `CRUD_CRUD_SERVICE_URL` (folder `crud` + compose service `crud-service`; also
`_HOST`, `_PORT`). Inside the same compose, use `http://crud-service:3000`. A caller should send the user id header
(`userid: <id>`) on writes so `creatorId` / `updaterId` are meaningful.

**The database** is the compose `mongo` service: Mia-Platform shows it in Data › In Docker (`vfs_data` → `docker`,
id `d-…`). Do not point `MONGODB_URL` at Mia-Platform's own managed MongoDB from inside the compose.

## 5. Test it

- Swagger UI of the running service: `<preview link>/documentation/` (the JSON spec at `/documentation/json`). The root
  path `/` has no page.
- `vfs_api` lists the routes; `vfs_api_send(service="crud", method, path, body)` sends one through the preview. Same
  from Mia-Platform's API tab.
- Data tab, In Docker store `d-…`: look at the `books` collection, its documents and indexes.
- Health: `GET /-/healthz` and `GET /-/ready`.

Requests to try (replace `$BASE` with the preview link, or `http://crud-service:3000` inside the stack):

```sh
curl -X POST "$BASE/books/" -H 'content-type: application/json' -H 'userid: ada' \
  -d '{"title":"Dune","author":"Frank Herbert","price":14.99}'          # → {"_id":"…"}
curl "$BASE/books/?_l=10&_s=-price&_p=title,price"                        # list, sorted, projected
curl "$BASE/books/?_q=%7B%22price%22%3A%7B%22%24lt%22%3A20%7D%7D"         # _q={"price":{"$lt":20}}
curl "$BASE/books/count?_st=PUBLIC,DRAFT"
curl -X PATCH "$BASE/books/<id>" -H 'content-type: application/json' -d '{"$set":{"price":9.99}}'
curl -X POST "$BASE/books/<id>/state" -H 'content-type: application/json' -d '{"stateTo":"TRASH"}'
curl "$BASE/books/export" -H 'accept: text/csv'
```

All routes, query parameters (`_q`, `_p`, `_rawp`, `_s`, `_l`, `_sk`, `_st`, `_useEstimate`, `_exportOpts`), headers
(`acl_rows`, `acl_read_columns`, `json-query-params-encoding`), bulk, import, upsert, state transitions and response
codes: [references/http-api.md](references/http-api.md). Read it when building a client or a test plan.

Traces: `ENABLE_TRACING=true` turns on the service's OpenTelemetry tracing. Whether its spans reach Mia-Platform's Traces tab
from inside a compose container is not documented; check `vfs_traces`, and fall back to the logs.

## 6. Deliver to Console Next (Publish → Mia-Platform Console)

Console Next delivers a compose file with two or more images and no `build:` **as a whole stack** (its decision
29): one Component per compose service, named `<system>-<service>`. A service with published `ports:` is an `api`
(the gateway reaches it); `expose:`-only is a `worker`; a data store or broker image (MongoDB, PostgreSQL, Kafka,
Redis, …) is a `datastore` with one replica, a PersistentVolumeClaim and a generated Secret `<component>-credentials`;
a one-shot service (`restart: "no"`, or awaited with `service_completed_successfully`) is a Job run after install.
`depends_on` sets the deploy order; `entrypoint`/`command`/`healthcheck`/`mem_limit` are carried. File and folder
mounts from anywhere in the project become ConfigMaps (text, 256 KiB a file, 512 KiB a folder). Compose service names
in env values, commands and mounted files (`mongo:27017`, `http://crud-service:3000`) are rewritten to the Kubernetes
Service names, ports unchanged. A private registry's image (e.g. `nexus.mia-platform.eu`) needs an **OCI registry
Credential for that host in Console Next**: the deploy writes the pull Secret from it. Everything delivered, rewritten
or left out is listed in the hand-off review.

For this compose file: `crud-service` → an `api` Component, `mongo` → a MongoDB `datastore` (dev only; the review says
production should use a managed one), the collection files → a ConfigMap, `mongo` in `MONGODB_URL` → the Service name.

Check in the review:
- **The MongoDB password.** `MONGO_INITDB_ROOT_PASSWORD` becomes a key of the generated `mongo` credentials Secret, and
  a `user:pw@host` URL that repeats it is read from that Secret. `MONGO_PASSWORD` is interpolated from the folder's
  `.env` and Mia-Platform's **variables** of the service, not from Mia-Platform's secrets: when the review warns that `MONGO_PASSWORD` has
  no value, check that `MONGODB_URL` still reads the generated password, or set `MONGODB_URL` on the Component.
- **`USER_ID_HEADER_KEY`** is carried (names ending in `_HEADER_KEY`, `_PATH`, `_NAME`, `_URL` are not treated as secrets).
  `KEY_VAULT_NAMESPACE` and `KMS_GCP_KEY_RING` are treated as secret-looking and left out: set them in Console Next when
  you use encryption.
- A managed MongoDB for production: point `MONGODB_URL` at it and drop the in-cluster one.

Not delivered (decision 29): `build:` services, `secrets:`/`configs:`, `extends`, `profiles`, binary or too big files,
paths outside the project, `privileged`, `network_mode`, more than one replica of a data store.

Option: Console Next's Catalog may hold the Marketplace item
`urn:mia-platform-catalog:marketplace.mia-platform.eu:v1:Plugin:crud-service`; an admin can make a Template from it
(Templates › from a Catalog item), which renders a Dockerfile `FROM <its dockerImage>`. It may not be set up.

## 7. Common errors

| Symptom | Cause and fix |
|---|---|
| Exits at start, env validation error naming `USER_ID_HEADER_KEY` / `MONGODB_URL` / `COLLECTION_DEFINITION_FOLDER` | Required variable missing. After Console Next delivery: check in the review that `MONGODB_URL` reads the generated `mongo` password (or points at the managed MongoDB) and set what is missing on the Component. |
| `invalid collection definition: …` | A collection file breaks the model schema: missing `name`, `endpointBasePath`, `schema`/`fields`, a default field, or an index missing `unique`. Fix the file named in the log. |
| `ENOENT … scandir` at start | `COLLECTION_DEFINITION_FOLDER` or `VIEWS_DEFINITION_FOLDER` points to a folder that does not exist: mount at least one file there, or unset `VIEWS_DEFINITION_FOLDER`. |
| Service up but every route 404 | No collection file in the folder (folder mount not delivered, or wrong path). Check the mounts and `COLLECTION_DEFINITION_FOLDER`. |
| `GET /books/` returns `[]` after a POST | Document is `DRAFT`. Use `_st=PUBLIC,DRAFT`, move it with `POST /books/<id>/state`, or set `"defaultState": "PUBLIC"`. |
| Start fails creating a unique index | Existing documents share a value, or lack the field (all count as `null`). Clean the data, or drop `unique`. |
| An index made by hand disappears | Indexes not in the file are dropped at start unless their name starts with `preserve_`. |
| `409` on insert / patch | Unique index violation (v7 returns 409, not 422). |
| `400` on a state change | Transition not allowed (e.g. PUBLIC → DELETED): go through TRASH. |
| `400` on a query or a field | v7 refuses fields not in the schema and strips them from GET answers. Add the field to the schema. |
| View rows missing | The pipeline must keep `__STATE__` in every output record; a view also needs its collection file with the same `name`. |
| `ECONNREFUSED mongo:27017` at start | MongoDB not ready yet: keep `depends_on: condition: service_healthy` and `restart: on-failure`. |
| GETs fail with `ALLOW_DISK_USE_IN_QUERIES=true` | Needs MongoDB 4.4 or later. |
| Pull denied for `nexus.mia-platform.eu/…` | No Nexus account in Connections: switch to `ghcr.io/mia-platform/crud-service:<7.x tag>`. |

More: https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/usage_best_practices and the v7
migration guide https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/guides/migration-guide-v7
