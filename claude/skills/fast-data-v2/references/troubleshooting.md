# Fast Data v2 troubleshooting

Find the first stage that does not move, then read its logs. Tools: `vfs_runnables(action="status")` (which
container exited), `vfs_runnables(action="logs", path="services/fastdata/compose.yaml", compose_service=<name>, tail=300)`,
Data tab In Docker / `vfs_data (what: kafka)` (messages per topic, consumer groups and lag), `vfs_data (what: table)` on
MongoDB / Postgres, Traces tab (the workloads export OpenTelemetry when `OTEL_EXPORTER_OTLP_ENDPOINT` is set).
Set `LOG_LEVEL=debug` on one workload to see each message.

## Starting

| Symptom | Cause | Fix |
|---|---|---|
| `401 Unauthorized`, `pull access denied`, `manifest unknown` for `nexus.mia-platform.eu/data-fabric/*` | No registry account for nexus, or the account is the person's but not the project owner's, or a wrong tag | The owner adds a Docker / OCI registry account (Mia-Platform › Features › Connections › Your accounts, `https://nexus.mia-platform.eu`). Check the tag in the Marketplace item. Never replace the image |
| "Docker is off" / `no_docker` | The plan has no "Docker in the sandbox" | Tell the person; a plan with it (or the admin) is needed |
| Out of memory, containers killed (exit 137) | The plan's memory | Lower `mem_limit`s, drop `sp-post` (Kango can read `.aggregated`), run fewer services |
| `topics` exits non-zero | Redpanda not ready, or a typo in a name | Its logs; it is idempotent, restart the stack |
| A workload exits at once with a configuration error | `config.json` does not match the image version's schema (e.g. `connections` missing since 0.5/0.6, Farm Data `producer`/`persistence` not nested in `config`) | Validate against `https://cdn.mia-platform.eu/runtime/platform/data-fabric/<svc>/v<ver>/<svc>.schema.json`; components.md shows the right shapes |
| Error about a missing `SERVICE_NAME` | Required since the 0.6.1 releases (Control Plane support) | Set `SERVICE_NAME` in `environment` |
| A workload starts but never consumes ("paused") | A `controlPlane` block without a reachable Control Plane: it waits for the desired state | Remove `controlPlane` in the sandbox (or set `onCreate: "resume"` / `resumeAfterMs` where the Control Plane exists) |
| `Unknown topic or partition` / topic not found | Topics are never auto-created by the workloads | Add the topic to the `topics` service |
| Mongezium: change stream error, "not a replica set", `$changeStream` unsupported | MongoDB standalone | `--replSet rs0` + `rs.initiate` (sandbox-run.md); the URL with `replicaSet=rs0` |
| Mongezium: permission on `changeStreamPreAndPostImages` | The user cannot run `collMod` on the collection | Give the role, or enable it on the collection beforehand |
| Debezium: `logical decoding requires wal_level >= logical` | Postgres default | `command: [postgres, -c, wal_level=logical]`, then recreate the container |
| Debezium: replication slot / publication errors after a reset | A slot left from an older run | Drop the slot (`pg_drop_replication_slot`) or wipe the `pg-data` and `debezium-data` volumes together |

## Messages do not move

| Symptom | Cause | Fix |
|---|---|---|
| `orders.raw` has messages with `{"schema": …, "payload": …}` | Debezium JSON schemas on | `debezium.format.value.schemas.enable=false` (and key), or `payloadSerdeStrategy: {"deserialize": "jsonWithSchema"}` in the SP |
| Amounts arrive as strings like `"AeY="` | Debezium `decimal.handling.mode=precise` (base64) | `decimal.handling.mode=string` (or `double`), convert in the SP |
| A Stream Processor stops and the service exits; lag grows | The function threw (e.g. `JSON.parse` of the key, a field of `null`) | Wrap what can throw; return `[]` to skip; or `onError: "dlq"` with a DLQ topic. A crash on one message repeats on restart until the code handles it |
| SP output is empty | The function returned an object, not an array; or `undefined` | Return `[{ key, payload }]` |
| SP reads `key.$oid` as undefined | The key arrives as a **string** | `JSON.parse(key)` |
| Farm Data consumes but `.aggregated` stays empty | Inputs not in Fast Data format (key not an object, no `op`), or the HEAD has no record yet, or the edge filter fields do not match (`local` = parent, `foreign` = child) | Look at one message per input topic; check field names and types (a number vs a string id never match) |
| Farm Data restarts every ~5 minutes | The internal-updates consumer is kicked out of the group | Its consumer: `queued.max.messages.kbytes: "96"`, `queued.min.messages: "160"`, `fetch.message.max.bytes: "40320"` |
| Farm Data slow, MongoDB busy | Missing `__sink_*` indexes | Create `__pk` unique, `value.<lookup field>`, `dependency.<child>.__pk` (or `two indexer`) |
| Updates in the source do not change the view, creates do | Debezium `before` has only the key (no `REPLICA IDENTITY FULL`), or Kango `partial` vs `strict` expectations | `ALTER TABLE … REPLICA IDENTITY FULL`; pick the write mode on purpose |
| Kango writes duplicates | No unique index on the key fields | Unique index on the key fields of the target collection |
| Dates stored as strings in MongoDB | Kango reads Extended JSON | Write `{"$date": "<ISO>"}` in the last SP |
| Mongezium does not re-snapshot after its topic was deleted / resume token lost | `snapshot: "initial"` only snapshots an empty topic | `snapshot: "when_needed"` |
| A full re-ingestion is needed (logic changed) | Topics keep old results | Sandbox: stop, wipe the volumes, start again. Production: the docs' Full Refresh pattern and the Control Plane |

## Reading the result

| Symptom | Cause | Fix |
|---|---|---|
| CRUD Service returns `[]` though documents exist | It returns `__STATE__: "PUBLIC"` documents by default, and needs its default fields | Add `__STATE__`, `createdAt`, `updatedAt`, `creatorId`, `updaterId` in the last SP (skill `mia-crud-service`) |
| CRUD Service fails at start | Collection definition invalid or missing | Skill `mia-crud-service` |
| Gateway answers 404 | Route prefix ≠ CRUD `endpointBasePath`, or method not GET | `envoy.yaml` routes (skill `mia-api-gateway-envoy`) |

Docs: https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/farm_data/configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/stream_processor/usage ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/kango/usage ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/mongezium_cdc/usage ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/runtime_management/application_configuration ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/best_practices/initial_load_full_refresh ·
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data/troubleshooting/debezium
