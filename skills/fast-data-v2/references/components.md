# Fast Data v2 components

One section per workload of the Fast Data Engine v2: what it is for, its image, environment variables,
configuration files and a minimal `config.json`. Keys come from the docs and from each version's JSON
schema (`https://cdn.mia-platform.eu/runtime/platform/data-fabric/<service>/v<version>/<service>.schema.json`).
Put that URL in `"$schema"` at the top of each `config.json`: editors then validate it. When a key is not
listed here, check the schema; do not guess.

## Common to all four workloads

- Written in Rust, configured by **one `config.json`** in the folder `CONFIGURATION_FOLDER` (default under
  the image's home, see each section) plus a few environment variables.
- Environment: `LOG_LEVEL` (`trace|debug|info|warn|error`, default `info`), `HTTP_PORT` (status routes and
  metrics, default `3000`), `CONFIGURATION_FOLDER`, `OTEL_EXPORTER_OTLP_ENDPOINT` (unset = no telemetry).
  The Marketplace items also set `SERVICE_NAME` (and `POD_NAME`) from the pod labels; since the 0.6.1
  releases (Control Plane support) a missing `SERVICE_NAME` is an explicit error: always set it to the
  service name.
- Probes: liveness `GET /-/healthz`, readiness `GET /-/ready` on `HTTP_PORT`. Metrics are exposed there too
  (see each component's Metrics page).
- `connections`: a map of named connections, `{"type": "kafka", "config": {<librdkafka props>}}` or
  `{"type": "mongodb", "config": {"url": …, "database"?: …, "appName"?: …}}`; the rest of the file refers to
  them by `connectionName`. Required since the 0.5.x/0.6.x schemas.
- **Secret resolution** (Kafka properties and MongoDB URLs): a value is a plain string, or
  `{"type": "env", "key": "ENV_NAME"}` (optional `"encoding": "base64"`), or
  `{"type": "file", "path": "/path"}` (optional `"key"` for one entry of an `.ini`/`.json` file).
  Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/secrets_resolution
- Topics must exist beforehand (`allow.auto.create.topics` is forced to `false`); partitions limit the
  replicas of a consumer.
- Consumer queue tuning (memory): `queued.min.messages`, `queued.max.messages.kbytes`; values per component
  below.
- `controlPlane` (optional, `{"grpcAddress": "http://control-plane:50051", "onCreate"?: "pause"|"resume",
  "resumeAfterMs"?: n}`): only with the Fast Data Control Plane deployed. Leave it out in the sandbox.

## Images and versions

All on `nexus.mia-platform.eu` (private: needs a Mia-Platform registry account). Latest in the public
Marketplace (`mia-platform-marketplace/public-catalog`, items `data-fabric-*`) as of 2026-11:

| Workload | Image | Config mount path (Marketplace) | Recommended resources (docs) |
|---|---|---|---|
| Mongezium | `nexus.mia-platform.eu/data-fabric/mongezium:0.5.0` | `/home/mongezium/.df/mongezium/config.json` | req 250m / 50MB, lim 1000m / 150MB |
| Stream Processor | `nexus.mia-platform.eu/data-fabric/stream-processor:0.8.1` (no DB cache); `:0.8.1-mongodb` (MongoDB cache); `:0.8.1-postgres` (PostgreSQL cache) | `/home/stream_processor/.df/stream-processor/config.json` + `…/processors/javascript/index.js` | req 100m / 20MB, lim 800m / 100MB |
| Farm Data | `nexus.mia-platform.eu/data-fabric/farm-data:0.6.3` | `/home/farm_data/.df/aggregation/config.json` | req 100m / 100MB, lim 1000m / 250MB |
| Kango | `nexus.mia-platform.eu/data-fabric/kango:0.6.2` | `/home/kango/.df/kango/config.json` | req 25m / 30MB, lim 300m / 90MB |

Control Plane compatibility (docs, Compatibility Matrix): Control Plane 0.2.0-mongodb needs Mongezium
>=0.5.0, Stream Processor >=0.6.3, Farm Data >=0.6.2, Kango >=0.6.2, MongoDB >=7.0. Check the CHANGELOG page
of each component before upgrading: 0.6.0 (SP, Farm Data, Kango) and 0.5.0 (Mongezium) made `connections`
mandatory; SP 0.7.0 forces cache keys to strings.

## Mongezium (MongoDB → Kafka CDC)

Purpose: watch MongoDB collections with change streams and produce Fast Data messages (`c`, `r` for
snapshot/replace, `u`, `d`). Its resume token travels in the Kafka headers of the messages it produced, so
it resumes after a restart.

Requirements: MongoDB in **replica set**; the user can read the oplog and enable
`changeStreamPreAndPostImages` on the watched collections; collections and topics exist.

Output: key `{"$oid": "<id>"}`, payload `{op, before, after, source, ts_ms}`.

Config keys (schema 0.5.0): `connections`, `collections[]` (`topic`, `namespace` as `<db>.<collection>`,
`snapshot`: `initial` (default: only when the topic never had a message) or `when_needed` (also when the
resume token is gone), `tombstone`: bool, default false), `persistence` (`connectionName`, `database`?,
`appName`?), `stream.consumer` and `stream.producer` (each `connectionName` + librdkafka props; the same
connection for both).

```json
{
  "$schema": "https://cdn.mia-platform.eu/runtime/platform/data-fabric/mongezium/v0.5.0/mongezium.schema.json",
  "connections": {
    "mongo": { "type": "mongodb", "config": { "url": { "type": "env", "key": "MONGODB_URL" } } },
    "kafka": { "type": "kafka", "config": { "bootstrap.servers": { "type": "env", "key": "KAFKA_BROKERS" } } }
  },
  "collections": [
    { "topic": "customers.raw", "namespace": "shop.customers", "snapshot": "when_needed", "tombstone": false }
  ],
  "persistence": { "connectionName": "mongo", "database": "shop" },
  "stream": {
    "consumer": { "connectionName": "kafka", "group.id": "mongezium-shop" },
    "producer": { "connectionName": "kafka" }
  }
}
```

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/mongezium_cdc/overview ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/mongezium_cdc/configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/mongezium_cdc/usage

## Stream Processor (transform Kafka → Kafka)

Purpose: run a user JavaScript function (QuickJS sandbox) on each message: map, filter, validate, convert
formats (e.g. Debezium → Fast Data), fan out. Stateful with caches.

Files: `config.json` at the root of `CONFIGURATION_FOLDER`, the function at
`processors/javascript/index.js` (ES module, `export default function`).

Config keys (schema 0.8.1):

- `connections` (kafka, mongodb, and postgres for the `-postgres` image).
- `consumer`: `type: "kafka"`, `topic`, `connectionName`, `commitIntervalMs` (default 500), `config`
  (librdkafka; `group.id` **required**).
- `producer`: `type: "kafka"`, `topic`, `connectionName`, `config`, `partitionerSettings` (`"all"` default,
  `"one"`, `"lowerHalf"`, `"upperHalf"`, or a list of partition indexes).
- `processor`: `type: "javascript"`, `interruptMs` (default 5000), `consoleBuffer`, `maxStackSize`,
  `maxHeapSize`, `payloadSerdeStrategy: {"deserialize": "json" | "jsonWithSchema" | "string"}`
  (`jsonWithSchema` unwraps a Kafka Connect `{schema, payload}` envelope); `onError`: fail fast (default) or
  `"dlq"` with a `dlq` producer config (`type`, `topic`, `connectionName`).
- `caches` (optional, by name): `mongodb` (`connectionName`, `collection`, `database`?, `appName`?),
  `in-memory`, `farm-data` (`url`, `head`, `http2`?), `http-rest` (`url`, `get{path, method, headers?, query?}`),
  `postgres` (`connectionName`, `table`, `schema`?: `-postgres` image).
- Recommended consumer queue: `queued.max.messages.kbytes: "32840"`, `queued.min.messages: "5000"`.

The function (docs, Usage):

```js
// key: a string (JSON.parse it when the producer wrote an object); payload: parsed per payloadSerdeStrategy,
// null for a tombstone. Return an ARRAY of {key, payload}; [] / null / undefined produce nothing.
export default function process({ key, payload }, caches) {
  if (!payload) return [{ key, payload: null }] // forward tombstones
  return [{ key, payload }]
}
```

A thrown error (or a rejected promise) stops consumption and the service exits (unless `onError: "dlq"`):
wrap what may throw. The output payload must be an object. Keep the key unchanged when you can (it keeps
ordering). Caches: `caches("name")` returns the cache or nothing (check it); MongoDB cache `get` →
`{value, v}`, `set`, `update(key, value, v)` (optimistic lock: `ConcurrentModification`), `delete`.

```json
{
  "$schema": "https://cdn.mia-platform.eu/runtime/platform/data-fabric/stream-processor/v0.8.1/stream-processor.schema.json",
  "connections": {
    "kafka": { "type": "kafka", "config": { "bootstrap.servers": { "type": "env", "key": "KAFKA_BROKERS" } } }
  },
  "consumer": {
    "type": "kafka", "topic": "orders.raw", "connectionName": "kafka",
    "config": { "group.id": "sp-orders", "client.id": "sp-orders", "auto.offset.reset": "earliest",
                "queued.max.messages.kbytes": "32840", "queued.min.messages": "5000" }
  },
  "producer": { "type": "kafka", "topic": "orders.normalized", "connectionName": "kafka" },
  "processor": { "type": "javascript", "payloadSerdeStrategy": { "deserialize": "json" } }
}
```

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/stream_processor/overview ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/stream_processor/configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/stream_processor/usage

## Farm Data (multi-stream aggregation)

Purpose: join several Fast Data streams into one aggregated record per HEAD entity (the raw Single View),
incrementally, keeping state in MongoDB. Replaces v1's Single View Trigger Generator + Single View Creator.

Extra env: `FARM_DATA_ALGORITHM` = `default` (incremental) or `full` (aggregation only on the HEAD).

Config keys (schema 0.6.3; the docs' example page and tutorial show an older, flat shape: follow the schema
and the Marketplace template, as below):

- `id`: 8-16 chars, `^[A-Za-z][A-Za-z0-9_]*$`; names the state collections `__sink_<id>_<node>`.
- `connections`.
- `consumers`: `{"type": "kafka", "config": {"<node id>": {"topic", "connectionName", "commitIntervalMs"?, <librdkafka props flat: "group.id", "client.id", …>}}}`.
  One entry per graph node, same key as the node `id`. Same `group.id` for all; recommended
  `queued.min.messages: "1000"`, `queued.max.messages.kbytes: "16384"` (or `"500"`/`"8192"` from the Marketplace).
- `producer`: `{"type": "kafka", "config": {"topic", "connectionName", <librdkafka props>}}` (snappy,
  idempotent, `acks=all` forced).
- `processor.graph`: `nodes[]` (`id`, `edges: {in: [edge ids], out: [edge ids]}`; a node with no `in` is a
  HEAD) and `edges[]` (`id`, `filter`). Filter: `{"$eq": [{"foreign": [path…]}, {"local": [path…]} | constant]}`,
  read as `local.<path> == foreign.<path>`; `foreign` is the child, `local` the parent. Operators `$and`,
  `$or`, `$not`, `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$contains`, `$ncontains`,
  `$isArray`, `$regex`. No filter = cartesian product: always set one.
- `processor.persistence`: `{"type": "mongo", "config": {"connectionName", "database"?, "appName"?}}`.
- `processor.internalUpdates`: `{"type": "kafka", "config": {"topic", "connectionName", "compressionWindowMs"? (250), "consumer"?: {…}, "producer"?: {…}}}`.
  Give it its own topic and this consumer: same `group.id`, own `client.id`,
  `queued.max.messages.kbytes: "96"`, `queued.min.messages: "160"`, `fetch.message.max.bytes: "40320"`
  (otherwise the consumer is kicked out of the group after ~5 minutes and the service restarts).
- `processor.mode`: `read-delete` (default: `c`/`u` become `r`, no `before`), `operation-forwarding`,
  `key-only` (no payload; read it from Farm Data's REST API `/heads/{node}/items/{key}` or an SP `farm-data` cache).

State collections need indexes (docs, Usage › Persistence): on each `__sink_<id>_<node>`, a unique
`{"__pk": 1}`, one `{"value.<field>": 1}` per field used to look the node up from an edge, and
`{"dependency.<child>.__pk": 1}` per child. In the sandbox create them in the Mongo init script. MongoDB must sustain heavy IO in production (docs: >= 2400 IOPS).

Input must be Fast Data messages; tombstones are ignored. Output: Fast Data messages; a delete also
produces a tombstone.

Minimal example: [sandbox-run.md](sandbox-run.md) § fd-farm-data.

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/farm_data/overview ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/farm_data/configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/farm_data/usage

## Kango (Kafka → MongoDB)

Purpose: persist a Fast Data stream to a MongoDB collection; anywhere in the pipeline (final Single View,
digital twin, checkpoint, backup).

Config keys (schema 0.6.2): `connections`; `consumer` (`type: "kafka"`, `topic`, `connectionName`,
`commitIntervalMs`?, `config` with `group.id` etc.); `persistence` (`connectionName`, `collection`,
`database`?, `appName`?, `maxBatchSize` default 1000, `writeIntervalMs` default 1000); `settings.writeMode`:
`strict` (default: the document becomes exactly `after`) or `partial` (merge `after` into the document).

Behaviour: the message key's fields identify the document: give them a **unique index**. `after`/`before`
may be objects or JSON strings; a Kafka Connect `{payload: …}` envelope is accepted. Fields are read as
MongoDB Extended JSON: a date stays a string unless written `{"$date": "…"}`; `{"$oid": …}`,
`{"$numberLong": …}`, `{"$numberDecimal": …}` likewise. Recommended queue: `"32840"` / `"5000"`.

```json
{
  "$schema": "https://cdn.mia-platform.eu/runtime/platform/data-fabric/kango/v0.6.2/kango.schema.json",
  "connections": {
    "kafka": { "type": "kafka", "config": { "bootstrap.servers": { "type": "env", "key": "KAFKA_BROKERS" } } },
    "mongo": { "type": "mongodb", "config": { "url": { "type": "env", "key": "MONGODB_URL" } } }
  },
  "consumer": {
    "type": "kafka", "topic": "customer-orders.product", "connectionName": "kafka",
    "config": { "group.id": "kango-customer-orders", "auto.offset.reset": "earliest" }
  },
  "persistence": { "connectionName": "mongo", "database": "views", "collection": "customer_order_view" },
  "settings": { "writeMode": "strict" }
}
```

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/kango/overview ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/kango/configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/kango/usage

## Fast Data Control Plane (runtime management, optional)

A Marketplace application (Control Plane `data-fabric/piper` with `-mongodb` persistence, Control Plane
Frontend, an Envoy gateway with WebSocket upgrade) that shows the pipelines of a namespace and pauses /
resumes each consumer (initial load and full refresh, leaf-to-head). Needs Kubernetes RBAC (get/list/watch
configmaps and deployments), the `controlPlane` block in every workload and `SERVICE_NAME` from the label
`app.kubernetes.io/name`. Not part of the sandbox stack (it discovers workloads through Kubernetes).
Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/runtime_management/overview ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/runtime_management/application_configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/runtime_management/compatibility_matrix

## Architectures (docs, Architecture)

- **Single View data product** (most common): CDC per table → Stream Processor per stream → Farm Data → post
  Stream Processor → Kango → MongoDB.
- **Digital twin / legacy decoupling**: CDC → Stream Processor (normalize) → Kango, one projected
  collection per table, no aggregation.
- **Advanced multi-source**: several sources and Farm Data instances, Stream Processors before, between and
  after aggregation, Kango at any point.
- **Full refresh** (Best Practices): a backup flow (Kango → MongoDB → Mongezium → backup topic) that a paused
  Stream Processor re-ingests on demand, with partitioned output (`partitionerSettings`).

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/architecture ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/fast_data_engine ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/concepts ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/tutorials/basic-pipeline ·
Marketplace items: https://github.com/mia-platform-marketplace/public-catalog/tree/main/items/plugin (`data-fabric-*`)
