# Debezium: CDC from relational databases

Fast Data v2 ships its own CDC only for MongoDB (Mongezium). For PostgreSQL, MySQL, Oracle, DB2, SQL Server
and the other databases Debezium supports, Debezium produces the change events and a Stream Processor turns
them into Fast Data messages (docs, Basic Pipeline tutorial: "sp-orders").

## Three ways to run it

| Way | Image | Offsets kept in | When |
|---|---|---|---|
| Debezium Server (upstream) | `quay.io/debezium/server:3.6.3.Final` (public) | a file (`FileOffsetBackingStore`, default) or Redis | **Sandbox**: one container, a properties file |
| Mia-Platform Debezium Server plugin | `nexus.mia-platform.eu/fast-data/connectors/debezium-server:1.0.3` (private; Marketplace `debezium-server-for-postgresql`, `-for-mysql`, templates for Oracle, DB2, generic) | Redis (required by the plugin's config) | Console with the Marketplace item; adds a JMX Prometheus exporter |
| Debezium on Kafka Connect | `quay.io/debezium/connect` (public) | Kafka topics (`CONFIG_STORAGE_TOPIC`, `OFFSET_STORAGE_TOPIC`, `STATUS_STORAGE_TOPIC`) | Many connectors; configured at runtime with `PUT /connectors/<name>/config` |

The Mia plugin reads `/debezium/conf/application.properties` and takes `HTTP_PORT` (3000), `METRICS_HTTP_PORT`
(3001), `LOG_LEVEL`, `REDIS_HOSTNAME`/`REDIS_PORT`, `DEBEZIUM_REDIS_USERNAME`/`PASSWORD`, `DATABASE_HOSTNAME`/
`PORT`, `DEBEZIUM_DB_USERNAME`/`PASSWORD`, `TOPIC_PREFIX`, `TABLES_LIST` (Postgres also `DATABASE_NAME`,
`SCHEMAS_LIST`), `KAFKA_BROKERS`, `KAFKA_USERNAME`/`PASSWORD`, `KAFKA_CLIENT_ID`. The upstream image reads
`/debezium/config/application.properties` and keeps data (the offset file) in `/debezium/data`; health on
`GET /q/health`, HTTP port `quarkus.http.port` (default 8080).

## Prepare the source database

PostgreSQL (docs: Debezium Server CDC › PostgreSQL; Debezium PostgreSQL connector):

- Logical decoding: `wal_level=logical` (in the sandbox: `command: ["postgres", "-c", "wal_level=logical"]`).
  Plugin `pgoutput` (built in since Postgres 10) or `decoderbufs` (to install).
- A user with `LOGIN REPLICATION` and `SELECT` on the observed tables:
  ```sql
  CREATE ROLE debezium LOGIN REPLICATION PASSWORD '…';
  GRANT SELECT ON ALL TABLES IN SCHEMA public TO debezium;
  ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO debezium;
  ```
  (In the sandbox the `postgres` superuser is fine; Debezium then creates its publication itself.)
- `ALTER TABLE <table> REPLICA IDENTITY FULL;` so that `before` carries the whole row on update and delete
  (otherwise only the primary key): Farm Data and Kango work on full records ("Fast Data needs the whole
  record in every message", docs, Connectors overview).

MySQL: binlog on, a user with `SELECT, RELOAD, SHOW DATABASES, REPLICATION SLAVE, REPLICATION CLIENT`.
Oracle: `ARCHIVELOG`, supplemental logging, LogMiner grants (long list in the docs). DB2: see the docs page.

## Debezium Server for PostgreSQL → Kafka (sandbox)

`services/fd-debezium/application.properties`, mounted at `/debezium/config/application.properties`. The
keys are Debezium's (`debezium.source.*` = connector properties, `debezium.sink.kafka.producer.*` = Kafka
producer properties):

```properties
debezium.sink.type=kafka
debezium.sink.kafka.producer.bootstrap.servers=redpanda:9092
debezium.sink.kafka.producer.key.serializer=org.apache.kafka.common.serialization.StringSerializer
debezium.sink.kafka.producer.value.serializer=org.apache.kafka.common.serialization.StringSerializer

debezium.source.connector.class=io.debezium.connector.postgresql.PostgresConnector
debezium.source.offset.storage.file.filename=/debezium/data/offsets.dat
debezium.source.offset.flush.interval.ms=0
debezium.source.database.hostname=postgres
debezium.source.database.port=5432
debezium.source.database.user=postgres
debezium.source.database.password=postgres
debezium.source.database.dbname=shop
debezium.source.plugin.name=pgoutput
debezium.source.topic.prefix=pg
debezium.source.table.include.list=public.orders
debezium.source.decimal.handling.mode=string
debezium.source.tombstones.on.delete=true

# plain JSON (no {schema, payload} wrapper); otherwise use payloadSerdeStrategy jsonWithSchema in the SP
debezium.format.key=json
debezium.format.value=json
debezium.format.key.schemas.enable=false
debezium.format.value.schemas.enable=false

# route pg.public.orders -> orders.raw (Fast Data naming)
debezium.transforms=Reroute
debezium.transforms.Reroute.type=io.debezium.transforms.ByLogicalTableRouter
debezium.transforms.Reroute.topic.regex=pg\\.public\\.(.+)
debezium.transforms.Reroute.topic.replacement=$1.raw
debezium.transforms.Reroute.key.enforce.uniqueness=false
```

Notes:

- Topic name without the router: `<topic.prefix>.<schema>.<table>` (here `pg.public.orders`). Create the
  target topic before starting (`orders.raw`).
- The Mia docs' examples (Kafka over SASL_SSL with SCRAM, Redis offsets) show the production shape; in
  production keep secrets out of the file. Debezium Server reads its configuration through MicroProfile
  Config, which also reads environment variables (the docs say so; check the Debezium Server page for the
  exact name mapping before relying on it) — in Console the Mia plugin interpolates `{{VARIABLES}}` instead.
- `decimal.handling.mode=string` (or `double`): the default `precise` writes NUMERIC as base64 bytes.
  Temporal types: see the connector's "Data type mappings" (e.g. `timestamp` as epoch microseconds).
- `snapshot.mode` controls the initial load of existing rows (`op: "r"`); default `initial`.

## Debezium on Kafka Connect (alternative)

Env of `quay.io/debezium/connect` (docs, Debezium Connect CDC): `BOOTSTRAP_SERVERS`, `GROUP_ID`,
`CONFIG_STORAGE_TOPIC`, `OFFSET_STORAGE_TOPIC`, `STATUS_STORAGE_TOPIC`, `CONNECT_KEY_CONVERTER_SCHEMAS_ENABLE=false`,
`CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE=false`, `CONNECT_*` SASL settings. Then
`PUT http://connect:8083/connectors/<name>/config` with the connector JSON (`connector.class`,
`database.*`, `topic.prefix`, `table.include.list`, …). It needs its three internal topics and a
call after start (a one-shot `curl` service in compose); heavier than Debezium Server for one source.

## What a Debezium message looks like, and the conversion

With schemas disabled: key `{"id": 1001}`; value (envelope):

```json
{ "before": null, "after": { "id": 1001, "customer_id": "6660000000000000000000ab", "amount": "49.99", "status": "pending" },
  "source": { "db": "shop", "schema": "public", "table": "orders", "ts_ms": 1717171717000 },
  "op": "c", "ts_ms": 1717171717123 }
```

`op` already uses `c`/`r`/`u`/`d`; what Fast Data needs is the record id in the **key** as an object, and
`{op, before, after, source?, ts_ms?}` in the payload. A delete is followed by a tombstone (null value).

```js
// services/fd-sp-orders/processors/javascript/index.js
export default function process({ key, payload }) {
  if (!payload) return []                       // Debezium tombstone: Farm Data ignores them anyway
  const { op, before, after, source, ts_ms } = payload
  const row = after || before
  if (!row || row.id == null) return []
  const toFd = (r) => (r ? { ...r, orderId: String(r.id), amount: r.amount == null ? null : Number(r.amount) } : null)
  return [{
    key: { orderId: String(row.id) },
    payload: { op, before: toFd(before), after: toFd(after), source: { db: source?.db, table: source?.table, ts_ms: source?.ts_ms }, ts_ms },
  }]
}
```

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/tutorials/basic-pipeline ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data/connectors/overview_connectors ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data/connectors/debezium_cdc ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data/connectors/debezium_connect_cdc ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data/troubleshooting/debezium ·
https://debezium.io/documentation/reference/stable/operations/debezium-server.html ·
https://debezium.io/documentation/reference/stable/connectors/postgresql.html ·
https://github.com/debezium/container-images/tree/main/server
