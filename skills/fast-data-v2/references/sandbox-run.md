# Run a Fast Data v2 pipeline in the Mia-Platform sandbox

A complete, minimal end-to-end pipeline, the one of the docs' Basic Pipeline tutorial: **customers** in
MongoDB (Mongezium) and **orders** in PostgreSQL (Debezium) become a **customer_order_view** Single View in
MongoDB, read through the CRUD Service behind an Envoy gateway.

```
mongo shop.customers ─Mongezium─▶ customers.raw ─sp-customers─▶ customers.normalized ─┐
postgres public.orders ─Debezium─▶ orders.raw ─sp-orders─▶ orders.normalized ─────────┤
                                                                                       ▼
            views.customer_order_view ◀─Kango─ customer-orders.product ◀─sp-post─ customer-orders.aggregated ◀─ Farm Data (custordview)
                     │
              crud-service ◀── gateway (Envoy, :8080, GET only) ◀── preview / API tab
```

## What the sandbox must have

- **Docker in the sandbox** (plan feature). Memory: about 3.5 GB with the limits below (Redpanda 768m,
  Debezium 768m, MongoDB 640m, Postgres 256m, CRUD Service 256m, Farm Data 256m, five small Rust workloads
  ~128m each, Envoy 64m, plus the one-shot setup containers). A plan with 4 GB is tight; check
  `sandbox_status (view: processes)`.
- **A Docker / OCI registry account for `nexus.mia-platform.eu`** (Mia-Platform › Features › Connections › Your
  accounts, the project **owner's**; Registry URL `https://nexus.mia-platform.eu`, username + Nexus user
  token, pull only). Only the four `data-fabric/*` images need it; everything else is public. A Sandbox
  admin can also give the registry to everyone (the organization's registries).
- Image versions: see [components.md](components.md) § Images and versions.

## Files

```
services/fastdata/compose.yaml
services/fastdata/init/mongo-init.js
services/fastdata/init/postgres-init.sql
services/fastdata/crud/collections/customer_order_view.json   (write it with skill mia-crud-service)
services/fastdata/gateway/envoy.yaml                         (skill mia-api-gateway-envoy for more)
services/fd-debezium/application.properties                  (references/debezium.md)
services/fd-mongezium/config.json
services/fd-sp-customers/config.json + processors/javascript/index.js
services/fd-sp-orders/config.json + processors/javascript/index.js   (function in references/debezium.md)
services/fd-farm-data/config.json
services/fd-sp-post/config.json + processors/javascript/index.js
services/fd-kango/config.json
```

The `fd-*` folders hold only configuration; the stack mounts their files (Console Next delivers them with the
stack, not on their own). There is nothing to start in them.

### services/fastdata/compose.yaml

```yaml
name: fastdata

x-fd: &fd
  restart: on-failure
  mem_limit: 128m
  depends_on:
    topics: { condition: service_completed_successfully }
    mongo-init: { condition: service_completed_successfully }

x-fd-env: &fd-env
  KAFKA_BROKERS: redpanda:9092
  MONGODB_URL: mongodb://mongo:27017/?replicaSet=rs0
  LOG_LEVEL: info
  HTTP_PORT: "3000"

services:
  redpanda:
    image: redpandadata/redpanda:v25.3.18
    command: [redpanda, start, --mode, dev-container, --smp, "1", --memory, 512M, --reserve-memory, 0M,
              --kafka-addr, "PLAINTEXT://0.0.0.0:9092", --advertise-kafka-addr, "PLAINTEXT://redpanda:9092"]
    expose: ["9092"]
    mem_limit: 768m
    volumes: [redpanda-data:/var/lib/redpanda/data]
    healthcheck:
      test: ["CMD-SHELL", "rpk cluster health | grep -E 'Healthy:.+true' || exit 1"]
      interval: 5s
      retries: 30

  topics:                     # Fast Data never auto-creates topics: create them all first (idempotent)
    image: redpandadata/redpanda:v25.3.18
    depends_on: { redpanda: { condition: service_healthy } }
    entrypoint: ["/bin/sh", "-c"]
    command:
      - |
        for t in customers.raw orders.raw customers.normalized orders.normalized \
                 custordview.internal-updates customer-orders.aggregated customer-orders.product; do
          rpk topic describe "$$t" -X brokers=redpanda:9092 >/dev/null 2>&1 \
            || rpk topic create "$$t" -p 1 -X brokers=redpanda:9092 || exit 1
        done
    restart: "no"

  mongo:                      # one replica set for the source, Farm Data's state and the views
    image: mongo:8.0
    command: [--replSet, rs0, --bind_ip_all, --wiredTigerCacheSizeGB, "0.25"]
    expose: ["27017"]
    mem_limit: 640m
    volumes: [mongo-data:/data/db]
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval",
             "try { rs.status().ok } catch (e) { rs.initiate({_id: 'rs0', members: [{_id: 0, host: 'mongo:27017'}]}).ok }"]
      interval: 5s
      retries: 30

  mongo-init:
    image: mongo:8.0
    depends_on: { mongo: { condition: service_healthy } }
    command: [mongosh, "mongodb://mongo:27017/?replicaSet=rs0", --quiet, --file, /init/mongo-init.js]
    volumes: ["./init/mongo-init.js:/init/mongo-init.js:ro"]
    restart: "no"

  postgres:
    image: postgres:17.10
    command: [postgres, -c, wal_level=logical]
    environment: { POSTGRES_DB: shop, POSTGRES_USER: postgres, POSTGRES_PASSWORD: postgres }
    expose: ["5432"]
    mem_limit: 256m
    volumes:
      - "./init/postgres-init.sql:/docker-entrypoint-initdb.d/001-init.sql:ro"
      - pg-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d shop"]
      interval: 5s
      retries: 30

  debezium:
    image: quay.io/debezium/server:3.6.3.Final
    depends_on:
      postgres: { condition: service_healthy }
      topics: { condition: service_completed_successfully }
    mem_limit: 768m
    restart: on-failure
    volumes:
      - "../fd-debezium/application.properties:/debezium/config/application.properties:ro"
      - debezium-data:/debezium/data

  mongezium:
    <<: *fd
    image: nexus.mia-platform.eu/data-fabric/mongezium:0.5.0
    environment: { <<: *fd-env, SERVICE_NAME: mongezium }
    volumes: ["../fd-mongezium/config.json:/home/mongezium/.df/mongezium/config.json:ro"]

  sp-customers:
    <<: *fd
    image: nexus.mia-platform.eu/data-fabric/stream-processor:0.8.1
    environment: { <<: *fd-env, SERVICE_NAME: sp-customers }
    volumes:
      - "../fd-sp-customers/config.json:/home/stream_processor/.df/stream-processor/config.json:ro"
      - "../fd-sp-customers/processors/javascript/index.js:/home/stream_processor/.df/stream-processor/processors/javascript/index.js:ro"

  sp-orders:
    <<: *fd
    image: nexus.mia-platform.eu/data-fabric/stream-processor:0.8.1
    environment: { <<: *fd-env, SERVICE_NAME: sp-orders }
    volumes:
      - "../fd-sp-orders/config.json:/home/stream_processor/.df/stream-processor/config.json:ro"
      - "../fd-sp-orders/processors/javascript/index.js:/home/stream_processor/.df/stream-processor/processors/javascript/index.js:ro"

  farm-data:
    <<: *fd
    image: nexus.mia-platform.eu/data-fabric/farm-data:0.6.3
    mem_limit: 256m
    environment: { <<: *fd-env, SERVICE_NAME: farm-data }
    volumes: ["../fd-farm-data/config.json:/home/farm_data/.df/aggregation/config.json:ro"]

  sp-post:
    <<: *fd
    image: nexus.mia-platform.eu/data-fabric/stream-processor:0.8.1
    environment: { <<: *fd-env, SERVICE_NAME: sp-post }
    volumes:
      - "../fd-sp-post/config.json:/home/stream_processor/.df/stream-processor/config.json:ro"
      - "../fd-sp-post/processors/javascript/index.js:/home/stream_processor/.df/stream-processor/processors/javascript/index.js:ro"

  kango:
    <<: *fd
    image: nexus.mia-platform.eu/data-fabric/kango:0.6.2
    environment: { <<: *fd-env, SERVICE_NAME: kango }
    volumes: ["../fd-kango/config.json:/home/kango/.df/kango/config.json:ro"]

  crud-service:               # env and collection format: skill mia-crud-service
    image: ghcr.io/mia-platform/crud-service:7.2.5
    depends_on: { mongo-init: { condition: service_completed_successfully } }
    environment:
      MONGODB_URL: mongodb://mongo:27017/views?replicaSet=rs0
      COLLECTION_DEFINITION_FOLDER: /home/node/app/collections
      USER_ID_HEADER_KEY: miauserid
      CRUD_LIMIT_CONSTRAINT_ENABLED: "true"
      HTTP_PORT: "3000"
      LOG_LEVEL: info
    expose: ["3000"]
    mem_limit: 256m
    volumes: ["./crud/collections:/home/node/app/collections:ro"]

  gateway:                    # the preview's entry point; routes: skill mia-api-gateway-envoy
    image: envoyproxy/envoy:v1.36.13
    depends_on: [crud-service]
    ports: ["8080:8080"]       # Mia-Platform moves the host port; the preview opens this service
    mem_limit: 64m
    volumes: ["./gateway/envoy.yaml:/etc/envoy/envoy.yaml:ro"]

volumes:
  redpanda-data:
  mongo-data:
  pg-data:
  debezium-data:
```

Notes: the image tags were current public tags in 2026-11 (Mongo 8.0, Postgres 17, Redpanda v25.3,
Debezium 3.6, Envoy 1.36, CRUD Service 7.2); check them before pinning. Mia-Platform injects the OpenTelemetry
variables into every compose service: the Fast Data workloads honour `OTEL_EXPORTER_OTLP_ENDPOINT`, so
their spans can show in the Traces tab. The data stores show in the Data tab under "In Docker".

### services/fastdata/init/postgres-init.sql

```sql
CREATE TABLE orders (
  id          integer PRIMARY KEY,
  customer_id text NOT NULL,
  amount      numeric(10,2) NOT NULL,
  status      text NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);
ALTER TABLE orders REPLICA IDENTITY FULL;   -- full "before" on update/delete
INSERT INTO orders (id, customer_id, amount, status) VALUES (1000, '6660000000000000000000ab', 19.90, 'shipped');
```

### services/fastdata/init/mongo-init.js

```js
// wait for the replica set to have a primary
while (!db.hello().isWritablePrimary) { sleep(500) }

const shop = db.getSiblingDB('shop')
if (!shop.getCollectionNames().includes('customers')) {
  shop.createCollection('customers')
  shop.customers.insertOne({ _id: ObjectId('6660000000000000000000ab'), firstName: 'Alice', lastName: 'Smith', email: 'alice@example.com' })
}

// Farm Data state: __sink_<id>_<node> (docs, Farm Data Usage › Persistence)
const state = db.getSiblingDB('fd_state')
state.__sink_custordview_customers.createIndex({ __pk: 1 }, { unique: true })
state.__sink_custordview_customers.createIndex({ 'value.customerId': 1 })
state.__sink_custordview_customers.createIndex({ 'dependency.orders.__pk': 1 })
state.__sink_custordview_orders.createIndex({ __pk: 1 }, { unique: true })
state.__sink_custordview_orders.createIndex({ 'value.customer_id': 1 })

// Kango's target: the key fields need a unique index
db.getSiblingDB('views').customer_order_view.createIndex({ customerId: 1 }, { unique: true })
```

The indexes follow the rules of the Farm Data Usage page; the official `two indexer` CLI (private npm
package) computes them from the graph when it is available.

### services/fd-mongezium/config.json

```json
{
  "$schema": "https://cdn.mia-platform.eu/runtime/platform/data-fabric/mongezium/v0.5.0/mongezium.schema.json",
  "connections": {
    "mongo": { "type": "mongodb", "config": { "url": { "type": "env", "key": "MONGODB_URL" } } },
    "kafka": { "type": "kafka", "config": { "bootstrap.servers": { "type": "env", "key": "KAFKA_BROKERS" } } }
  },
  "collections": [ { "topic": "customers.raw", "namespace": "shop.customers", "snapshot": "when_needed" } ],
  "persistence": { "connectionName": "mongo", "database": "shop" },
  "stream": {
    "consumer": { "connectionName": "kafka", "group.id": "mongezium-shop" },
    "producer": { "connectionName": "kafka" }
  }
}
```

### services/fd-sp-customers/config.json (sp-orders and sp-post are the same with their topics)

```json
{
  "$schema": "https://cdn.mia-platform.eu/runtime/platform/data-fabric/stream-processor/v0.8.1/stream-processor.schema.json",
  "connections": {
    "kafka": { "type": "kafka", "config": { "bootstrap.servers": { "type": "env", "key": "KAFKA_BROKERS" } } }
  },
  "consumer": {
    "type": "kafka", "topic": "customers.raw", "connectionName": "kafka",
    "config": { "group.id": "sp-customers", "client.id": "sp-customers", "auto.offset.reset": "earliest",
                "queued.max.messages.kbytes": "32840", "queued.min.messages": "5000" }
  },
  "producer": { "type": "kafka", "topic": "customers.normalized", "connectionName": "kafka" },
  "processor": { "type": "javascript", "payloadSerdeStrategy": { "deserialize": "json" } }
}
```

- `fd-sp-orders`: `orders.raw` → `orders.normalized`, group `sp-orders`.
- `fd-sp-post`: `customer-orders.aggregated` → `customer-orders.product`, group `sp-post`.

### services/fd-sp-customers/processors/javascript/index.js

```js
// Mongezium key: '{"$oid":"…"}' as a string. Fast Data key: { customerId }.
export default function process({ key, payload }) {
  if (!payload) return []
  let customerId
  try { customerId = JSON.parse(key).$oid } catch { return [] }   // skip a key we cannot read
  if (!customerId) return []
  const withId = (doc) => (doc ? { ...doc, customerId } : null)
  return [{ key: { customerId }, payload: { ...payload, before: withId(payload.before), after: withId(payload.after) } }]
}
```

`fd-sp-orders/processors/javascript/index.js`: the Debezium → Fast Data function in [debezium.md](debezium.md).

### services/fd-farm-data/config.json

```json
{
  "$schema": "https://cdn.mia-platform.eu/runtime/platform/data-fabric/farm-data/v0.6.3/farm-data.schema.json",
  "id": "custordview",
  "connections": {
    "kafka": { "type": "kafka", "config": { "bootstrap.servers": { "type": "env", "key": "KAFKA_BROKERS" } } },
    "mongo": { "type": "mongodb", "config": { "url": { "type": "env", "key": "MONGODB_URL" }, "database": "fd_state" } }
  },
  "consumers": {
    "type": "kafka",
    "config": {
      "customers": { "topic": "customers.normalized", "connectionName": "kafka", "group.id": "farm-data-custordview",
                     "client.id": "fd-customers", "auto.offset.reset": "earliest",
                     "queued.min.messages": "1000", "queued.max.messages.kbytes": "16384" },
      "orders":    { "topic": "orders.normalized", "connectionName": "kafka", "group.id": "farm-data-custordview",
                     "client.id": "fd-orders", "auto.offset.reset": "earliest",
                     "queued.min.messages": "1000", "queued.max.messages.kbytes": "16384" }
    }
  },
  "producer": { "type": "kafka", "config": { "topic": "customer-orders.aggregated", "connectionName": "kafka" } },
  "processor": {
    "graph": {
      "nodes": [
        { "id": "customers", "edges": { "in": [], "out": ["customers->orders"] } },
        { "id": "orders", "edges": { "in": ["customers->orders"], "out": [] } }
      ],
      "edges": [
        { "id": "customers->orders",
          "filter": { "$eq": [ { "foreign": ["customer_id"] }, { "local": ["customerId"] } ] } }
      ]
    },
    "persistence": { "type": "mongo", "config": { "connectionName": "mongo", "database": "fd_state" } },
    "internalUpdates": {
      "type": "kafka",
      "config": {
        "topic": "custordview.internal-updates", "connectionName": "kafka", "compressionWindowMs": 250,
        "consumer": { "group.id": "farm-data-custordview", "client.id": "fd-internal-updates",
                      "queued.max.messages.kbytes": "96", "queued.min.messages": "160", "fetch.message.max.bytes": "40320" }
      }
    },
    "mode": "read-delete"
  }
}
```

The filter reads `customers.customerId == orders.customer_id` (`local` = parent, `foreign` = child).

### services/fd-sp-post/processors/javascript/index.js

Look at a real message on `customer-orders.aggregated` first (`vfs_data (what: kafka)`): the shape of the aggregated
record decides this code. The docs' tutorial reads the children of a node under the node id (`orders`).

```js
// Final Single View + the fields the CRUD Service expects (skill mia-crud-service).
export default function process({ key, payload }) {
  if (!payload) return []
  const { op, before, after } = payload
  const view = (raw) => {
    if (!raw) return null
    const orders = Array.isArray(raw.orders) ? raw.orders : []
    const now = { $date: new Date().toISOString() }       // Kango reads Extended JSON: a real BSON Date
    return {
      customerId: raw.customerId,
      fullName: `${raw.firstName ?? ''} ${raw.lastName ?? ''}`.trim(),
      email: raw.email ?? null,
      orders: orders.map((o) => ({ orderId: o.orderId, amount: o.amount, status: o.status })),
      totalOrders: orders.length,
      totalSpent: orders.reduce((sum, o) => sum + (Number(o.amount) || 0), 0),
      __STATE__: 'PUBLIC', creatorId: 'fast-data', updaterId: 'fast-data', createdAt: now, updatedAt: now,
    }
  }
  return [{ key, payload: { op, before: view(before), after: view(after) } }]
}
```

### services/fd-kango/config.json

As in [components.md](components.md) § Kango (topic `customer-orders.product`, database `views`, collection
`customer_order_view`, `writeMode: "strict"`).

### services/fastdata/gateway/envoy.yaml (read-only exposure of the view)

```yaml
static_resources:
  listeners:
    - name: frontend
      address: { socket_address: { address: 0.0.0.0, port_value: 8080 } }
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: frontend
                route_config:
                  virtual_hosts:
                    - name: data-products
                      domains: ["*"]
                      routes:
                        - match:
                            prefix: /customer-order-view
                            headers: [{ name: ":method", string_match: { exact: GET } }]
                          route: { cluster: crud-service }
                http_filters:
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
    - name: crud-service
      type: STRICT_DNS
      connect_timeout: 2s
      load_assignment:
        cluster_name: crud-service
        endpoints:
          - lb_endpoints:
              - endpoint: { address: { socket_address: { address: crud-service, port_value: 3000 } } }
```

The CRUD collection must expose `/customer-order-view` (its `endpointBasePath`): skill `mia-crud-service`.

## Start, follow, test

1. `vfs_runnables(action="list")`: no `problems`; `vfs_how_it_runs(action="list", service="fastdata")`
   shows the compose builder.
2. `vfs_get_preview_url(service_name="services/fastdata")`. First start: image pulls (the private ones need
   the nexus account). Then `vfs_runnables(action="status", path="services/fastdata/compose.yaml")`: the
   one-shot `topics` and `mongo-init` end "exited (0)", the others run.
3. Logs per stage: `vfs_runnables(action="logs", path=…, compose_service="sp-orders", tail=200)`.
4. Data tab, In Docker: topics `customers.raw` and `orders.raw` have the snapshot (`op: "r"`) messages; then
   each next topic; `views.customer_order_view` has Alice with order 1000.
5. Change the sources: insert order 1001 for Alice in Postgres, update Alice's email in MongoDB, delete an
   order. Each change reaches the view within seconds.
6. `vfs_api_send(service="services/fastdata", method="GET", path="/customer-order-view/")` returns the view
   (and `?customerId=6660000000000000000000ab` or the CRUD filter syntax, skill mia-crud-service).

Stop it when done (`vfs_preview_control(action: stop)`): services never start on their own again.

## What cannot run in the sandbox today

- The Fast Data Control Plane (it discovers workloads through Kubernetes RBAC): leave `controlPlane` out.
- The `two indexer` CLI unless the person has access to the private npm package: indexes by hand (above).
- Production-like Kafka (SASL/TLS, many partitions, replication): one Redpanda node, one partition per topic.

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/tutorials/basic-pipeline ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/farm_data/usage ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/stream_processor/usage ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/kango/usage ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/mongezium_cdc/usage
