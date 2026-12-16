---
name: fast-data-v2
description: Use when the person wants to build, run or change a Mia-Platform Fast Data v2 pipeline in their Mia-Platform sandbox or deliver it to Console Next - Fast Data, data products, single views, projections, digital twins, CDC (change data capture), Debezium, Debezium Server, Mongezium, Stream Processor, Farm Data (aggregation graph, DAG), Kango (Kafka to MongoDB), Fast Data message format (op c/r/u/d, before/after), Kafka topics and consumer groups of a pipeline, initial load / full refresh, Fast Data Control Plane, or exposing a Fast Data result through the CRUD Service and an API gateway. Covers the architecture, the config.json of each workload, a complete Docker Compose stack for the sandbox (Postgres + MongoDB sources, Redpanda, Debezium, the v2 workloads, MongoDB target, CRUD Service, Envoy), private image access (nexus.mia-platform.eu), testing with the Data and API tabs, and what Console Next can and cannot take today.
---

# Fast Data v2 in a Mia-Platform sandbox

Fast Data v2 turns changes in the systems of record into ready-to-read data products (Single Views) in
near real time. Everything flows through Kafka in one message format, and four workloads (the
"Fast Data Engine v2") do the work. Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/overview

## The pipeline in a few lines

```
source DB ──CDC──▶ <table>.raw ──Stream Processor──▶ <table>.normalized ─┐
(Postgres: Debezium, MongoDB: Mongezium)                                 ├─▶ Farm Data ─▶ <sv>.aggregated
                                                                          ┘   (DAG join, state in MongoDB)
<sv>.aggregated ──Stream Processor──▶ <sv>.product ──Kango──▶ MongoDB collection ──CRUD Service──▶ API gateway
```

- **CDC**: Mongezium (MongoDB change streams → Kafka, already in Fast Data format) or Debezium (Postgres,
  MySQL, Oracle, DB2… → Kafka in Debezium's envelope, converted by a Stream Processor).
- **Stream Processor**: a JavaScript function (`processors/javascript/index.js`) that maps, filters,
  validates or converts each message; optional caches make it stateful.
- **Farm Data**: joins several normalized streams along an aggregation graph (HEAD node + children, edge
  filters) and keeps its state in MongoDB `__sink_<id>_<node>` collections.
- **Kango**: writes a stream to a MongoDB collection (`strict` or `partial` write mode).
- **Fast Data message format**: Kafka key = the record identifier (an object), payload =
  `{ op: "c"|"r"|"u"|"d", before, after, source?, ts_ms? }`. Farm Data and Kango only accept this format.
- The result is read through the **CRUD Service** (load skill `mia-crud-service`) behind an **API gateway**
  (load skill `mia-api-gateway-envoy`). This skill does not repeat them.

Other shapes (a digital twin per table: CDC → Stream Processor → Kango, no Farm Data; several Farm Data
instances) are in [references/components.md](references/components.md) § Architectures.

## Before you start: what the sandbox needs

1. **Docker in the sandbox** (the plan's "Docker in the sandbox"; the seeded Full plan has it). The minimal
   stack uses about 3.5 GB of memory: say so if the plan is smaller (`sandbox_status (view: processes)`).
2. **Access to `nexus.mia-platform.eu`**: the four Fast Data images (`data-fabric/*`) are private (Fast Data
   is a licensed product). The project owner adds, in Mia-Platform › Features › Connections › Your accounts, a
   **Docker / OCI registry** account: Registry URL `https://nexus.mia-platform.eu`, username + Nexus user
   token, read-only. Mia-Platform uses the owner's accounts when it pulls a compose app's images. Without it the
   start fails with `401 Unauthorized` / `pull access denied`: tell the person, do not swap in other images.
   CRUD Service (`ghcr.io/mia-platform/crud-service`), Envoy, Debezium (`quay.io/debezium/*`), Redpanda, MongoDB and
   Postgres are public.
3. No Control Plane in the sandbox: leave `controlPlane` out of every config (see troubleshooting).

## The loop

### 1. Design (write it down first)

Ask or decide: source tables/collections and their keys, the Single View (its HEAD entity and its children
with the join fields), the target collection and the API path. Write the plan in `brain/` (topics, consumer
groups, graph) before writing configs. Name topics after the docs' convention: `<entity>.raw` (CDC),
`.normalized` / `.validated` / `.filtered` (Stream Processor), `.aggregated` (Farm Data), `.product` (final).
Concepts: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/concepts

### 2. Lay out the project

```
services/fd-<component>/            one folder per workload: only its config files (no compose file, never run alone)
  config.json                       (+ processors/javascript/index.js for a Stream Processor, application.properties for Debezium)
services/fastdata/compose.yaml      the sandbox stack: infra + every workload, bind-mounting ../fd-*/ files
services/fastdata/init/             mongo-init.js (replica set, collections, indexes, seed), postgres-init.sql
services/fastdata/crud/collections/ the CRUD Service collection definition (skill mia-crud-service)
services/fastdata/gateway/envoy.yaml the gateway routes (skill mia-api-gateway-envoy)
```

The full, working files are in [references/sandbox-run.md](references/sandbox-run.md). Keys of each
workload's `config.json`: [references/components.md](references/components.md). Debezium:
[references/debezium.md](references/debezium.md). Rules that matter:

- Connection strings via secret resolution, not literals: `"bootstrap.servers": {"type": "env", "key": "KAFKA_BROKERS"}`,
  `"url": {"type": "env", "key": "MONGODB_URL"}`. The same files then work in the sandbox and in Console Next.
- Mount each config file at the image's path, e.g.
  `../fd-kango/config.json:/home/kango/.df/kango/config.json:ro` (Console Next delivers file and folder mounts
  from anywhere in the project as ConfigMaps: text only, 256 KiB a file).
- Every topic exists before the workloads start (they never auto-create): a one-shot `topics` service.
- MongoDB runs as a replica set (Mongezium needs change streams); Postgres runs with `wal_level=logical`.
- Farm Data's `id` is 8-16 characters, `^[A-Za-z][A-Za-z0-9_]*$`; create its `__sink_*` indexes.

Write files with `vfs_write_file`; set the stack as its own app:
`vfs_how_it_runs(action="set", service="fastdata", builder="compose:compose.yaml")` if Mia-Platform does not pick it.

### 3. Run it

- `vfs_runnables(action="list")`: fix any `problems` (missing mounts) first.
- `vfs_get_preview_url(service_name="services/fastdata")` starts the stack; the preview opens the gateway
  (`vfs_runnables(action="set_entry", path=…, entry={service: "gateway", port: 8080})` if needed).
- Watch each part: `vfs_runnables(action="status" | "logs", path="services/fastdata/compose.yaml", compose_service="farm-data", tail=200)`.
  The first pull of the private images is the slow part.
- The `services/fd-*` folders are configuration only: there is nothing to start in them.

### 4. Test it, end to end

1. Data tab → In Docker (`vfs_data`, then the `docker: "d-…"` id): the topics exist and have
   messages at each stage (`vfs_data(what="kafka", view, topic)`; consumer groups with lag = a stuck stage).
2. Write to the source: insert a row in Postgres / a document in MongoDB (`vfs_data_preview_write` →
   `vfs_data_apply_write` on the in-Docker store). Follow it through `.raw` → `.normalized` → `.aggregated`
   → `.product` → the target collection (`vfs_data (what: table)`). Update and delete it too: `u` and `d` must
   reach the view.
3. The API: `vfs_api_send(service="services/fastdata", method="GET", path="/<your CRUD path>/")` through the
   gateway; then a filter on the Single View key.
4. Read the stage that does not move in its logs before changing anything
   ([references/troubleshooting.md](references/troubleshooting.md)).

Write a Stream Processor function only after you have looked at a real input message on its topic (key is a
**string**: `JSON.parse(key)` when it is an object; the function returns an **array** of `{key, payload}`).

### 5. Deliver to Console Next

Publish → Mia-Platform Console delivers the stack **as a whole**: one Component per compose service
(Redpanda, MongoDB and Postgres as datastores with a volume and generated passwords, the one-shot `topics`
and `mongo-init` as Jobs, the workloads as workers, the gateway as the API), every mounted file as a
ConfigMap, compose service names rewritten to the Kubernetes Service names. Before Publish: an OCI registry
Credential for `nexus.mia-platform.eu` in Console Next. What is left out and the remaining limits:
[references/console-next.md](references/console-next.md). Say plainly which steps the person must do in
Console Next after Publish.

## Report

Say which components run, the topics and the target collection, the API path and preview link, a message
you followed end to end, and anything left (private images not accessible, plan too small, Console Next gaps).

## References

- [references/components.md](references/components.md): each v2 workload (purpose, image, env, config, minimal example), architectures, versions.
- [references/debezium.md](references/debezium.md): Debezium Server for Postgres (and other DBs), the envelope, converting to Fast Data format.
- [references/sandbox-run.md](references/sandbox-run.md): the complete compose stack and every file it mounts.
- [references/console-next.md](references/console-next.md): delivery of the stack to Console Next, its limits.
- [references/troubleshooting.md](references/troubleshooting.md): symptoms → causes → fixes.
