---
name: mia-flow-manager
description: Load when running, configuring, testing or delivering the Mia-Platform Flow Manager Service (flow-manager, flow-manager-service, saga orchestrator, saga pattern, finite state machine, command/orchestration) in a Mia-Platform sandbox, or when someone mentions saga.json, machineDefinition, communicationProtocols, persistencyManagement, outputCommand, outgoingTransitions, businessStates, CONFIGURATIONS_FILE_PATH, SAGA_ID_PREFIX, POST /saga or POST /event.
---

# Mia-Platform Flow Manager Service

The Flow Manager is a component you add to an app, not the product this plugin connects to: a Mia-Platform
runtime plugin (a saga orchestrator) that you run as a service inside a Mia-Platform project.

## 1. What it is, when to use it

The Flow Manager orchestrates a **saga** (Saga pattern, Command/Orchestration approach). You give it a **finite state
machine** in a JSON configuration file. For each saga it:

1. creates the saga on `POST /saga` in the machine's `initialState`, generates the saga id, stores it, and sends that
   state's command;
2. sends a **command** (`outputCommand`: a label such as `executePayment`) on a channel (Kafka topic or REST call) each
   time the saga lands on a state;
3. waits for an **event** (`paymentExecuted`, `executePaymentError`) from the service that ran the command, and moves the
   saga along the matching `outgoingTransitions` entry;
4. stores every change (state, history, metadata) through a **persistency manager** (MongoDB, a REST service or a CRUD
   Service collection).

It carries the saga's **metadata** (business data it does not interpret) in every command, and merges the metadata sent
in events into it (first-level merge by default). It is the only writer of saga data.

Use it when a business process spans several services and needs one place that knows the state of each instance (an
order, a payment, an onboarding) with explicit error states. Do not use it for a single request/response, for scheduled
work (use a scheduled job), or when one service can do the whole flow in a transaction. It does not run business logic:
other services execute the commands. It does not check the machine for loops or dead ends. (The **Flow Manager
Router** is a different plugin.)

## 2. Configuration

Environment variables (the docs list only these two as the plugin's own):

| Name | Value |
|---|---|
| `CONFIGURATIONS_FILE_PATH` | Path of the JSON configuration file in the container, e.g. `/flow-configuration/saga.json` |
| `SAGA_ID_PREFIX` | Prefix of the generated saga ids, e.g. `order` |

Kafka brokers, consumer group, topics and the MongoDB connection string are **not** environment variables: they live
in the configuration file. The service is built on Mia-Platform's `custom-plugin-lib`, which also requires
`USERID_HEADER_KEY`, `GROUPS_HEADER_KEY`, `CLIENTTYPE_HEADER_KEY`, `BACKOFFICE_HEADER_KEY` and
`MICROSERVICE_GATEWAY_SERVICE_NAME` (the Mia-Platform Console sets them for you; set them yourself elsewhere) and reads
`HTTP_PORT` (3000) and `LOG_LEVEL`.

The configuration file is JSON with these top-level keys (validated at start; the first three are required and must not
be empty, or the service does not start):

- `communicationProtocols`: array of channels. Each has `id`, `type` (`kafka` or `rest`) and `configurations`.
  Kafka: `brokers` (array or comma-separated string), `inputTopics`, `outputTopics`, `consumerGroup` (required with
  `inputTopics`), `authenticationProperties` (KafkaJS `ssl`/`sasl`). REST: `protocol` (`http`|`https`), `endpoint`
  (host, no trailing slash), `method` (`POST`|`PUT`|`PATCH`), `path`, `port`, `headers`.
- `persistencyManagement`: `{ "type": "mongo", "configurations": { "connectionUri", "collectionName" } }`, or `rest`
  (`protocol`, `endpoint`, `method`, `path`, `port`, `headers`), or `crud` (`protocol`, `host`, `port`, `collectionName`, `headers`).
- `machineDefinition`: `initialState`, `creationEvent`, `states`, `businessStates` (required), `businessEvents`.
  Each state: `id`, `isFinal`, `businessStateId` (required), `description`, `outputCommand` (`channel`, `label`,
  optional `hook`, `sideEffects`), `outgoingTransitions` (`inputEvent`, `targetState`, optional `businessEventId`,
  `payloadValidationSchema`).
- `settings` (2.6.0+): `deepMergeMetadata` (`enabled`, `hook`), `throwOnUnexpectedEvents` (2.6.5+).

Message shapes: Kafka commands and events use the **saga id as message key** and the value
`{ "messageLabel": "...", "messagePayload": ... }`. REST commands are sent as
`{ "key": "<sagaId>", "value": { "messageLabel", "messagePayload" } }` to `method protocol://endpoint:port path` and need a
2xx answer. Events come back on Kafka (`inputTopics`) or on `POST /event` with the same `{ key, value }` body.

Full key list, the three persistency types, hooks, secrets resolution (`{ "type": "file", "path": ... }`) and the
docs' invalid examples: read [references/configuration.md](references/configuration.md) before writing a non-trivial
configuration or when the service refuses its file.

### REST API

| Route | What it does |
|---|---|
| `POST /saga` | Body `{ "associatedEntityId": "<string>", "metadata": { ... } }` (both required, no other keys). Creates the saga, sends the first command, answers with the `sagaId`. |
| `POST /event` | Body `{ "key": "<sagaId>", "value": { "messageLabel": "<event>", "messagePayload": { ... } } }`. Moves the saga. Exposed when a REST channel is configured (with Kafka only, send events on Kafka). |
| `GET /machine-definition` | The machine in use (`/configuration` is deprecated). |
| `/-/healthz`, `/-/ready`, `/-/metrics` | Probes and Prometheus metrics (standard Mia-Platform plugin routes; since 2.4.0 the probes fail when Kafka drops). |

There is no documented route to read a saga: read it from the persistency store (the MongoDB collection) instead.

## 3. Minimal working example (Kafka + MongoDB)

An order saga: `orderCreated` (command `executePayment`) → `orderPaid` (command `shipOrder`) → `orderShipped`, with
`orderFailed` for errors. Folder `services/order-saga/`:

`services/order-saga/config/saga.json`:

```json
{
  "communicationProtocols": [
    { "id": "kafka", "type": "kafka", "configurations": {
      "brokers": ["kafka:9092"], "inputTopics": ["order-events"], "outputTopics": ["order-commands"],
      "consumerGroup": "flow-manager" } }
  ],
  "persistencyManagement": { "type": "mongo",
    "configurations": { "connectionUri": "mongodb://mongo:27017/sagas", "collectionName": "sagas" } },
  "machineDefinition": {
    "initialState": "orderCreated",
    "creationEvent": "__created__",
    "states": [
      { "id": "orderCreated", "isFinal": false, "businessStateId": 0,
        "outputCommand": { "channel": "kafka", "label": "executePayment" },
        "outgoingTransitions": [
          { "inputEvent": "paymentExecuted", "targetState": "orderPaid" },
          { "inputEvent": "executePaymentError", "targetState": "orderFailed", "businessEventId": 1 } ] },
      { "id": "orderPaid", "isFinal": false, "businessStateId": 0,
        "outputCommand": { "channel": "kafka", "label": "shipOrder" },
        "outgoingTransitions": [
          { "inputEvent": "orderShipped", "targetState": "orderShipped", "businessEventId": 0 },
          { "inputEvent": "shipOrderError", "targetState": "orderFailed", "businessEventId": 1 } ] },
      { "id": "orderShipped", "isFinal": true, "businessStateId": 1 },
      { "id": "orderFailed", "isFinal": true, "businessStateId": 2 }
    ],
    "businessStates": [
      { "id": 0, "description": "In progress" }, { "id": 1, "description": "Completed" },
      { "id": 2, "description": "Failed" } ],
    "businessEvents": [ { "id": 0, "description": "Order shipped" }, { "id": 1, "description": "Order failed" } ]
  }
}
```

`services/order-saga/compose.yaml` (the plugin and its dependencies; Console Next delivers them all, see section 6):

```yaml
services:
  flow-manager:
    image: nexus.mia-platform.eu/core/flow-manager:2.7.0
    ports: ["3000:3000"]
    environment:
      HTTP_PORT: "3000"
      LOG_LEVEL: info
      CONFIGURATIONS_FILE_PATH: /flow-configuration/saga.json
      SAGA_ID_PREFIX: order
      USERID_HEADER_KEY: miauserid
      USER_PROPERTIES_HEADER_KEY: miauserproperties
      GROUPS_HEADER_KEY: miausergroups
      CLIENTTYPE_HEADER_KEY: client-type
      BACKOFFICE_HEADER_KEY: isbackoffice
      MICROSERVICE_GATEWAY_SERVICE_NAME: microservice-gateway
    volumes:
      - ./config/saga.json:/flow-configuration/saga.json:ro
    depends_on:
      mongo: { condition: service_started }
      kafka-init: { condition: service_completed_successfully }
  mongo:
    image: mongo:8.0
    volumes: [mongo-data:/data/db]
  kafka:
    image: apache/kafka:3.9.1
    environment:
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qg
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
    healthcheck:
      test: ["CMD-SHELL", "/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server kafka:9092 >/dev/null 2>&1"]
      interval: 5s
      timeout: 10s
      retries: 20
  kafka-init:
    image: apache/kafka:3.9.1
    depends_on: { kafka: { condition: service_healthy } }
    restart: "no"
    command: ["/bin/sh", "-c", "for t in order-commands order-events; do /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:9092 --create --if-not-exists --topic $$t --partitions 1 --replication-factor 1; done"]
volumes:
  mongo-data:
```

A REST-only variant (no Kafka: commands go to an HTTP stub, events come in on `POST /event`) and notes on writing the
services that execute commands: [references/examples.md](references/examples.md). Read it when the person does not
want Kafka, or asks how to build the payment/shipping services.

## 4. Run it in the Mia-Platform sandbox

- Needs the plan's "Docker in the sandbox". The compose has only `image:` services, so set the builder once:
  `vfs_how_it_runs(action="set", service="order-saga", builder="compose:compose.yaml")`. The preview entry point is
  `flow-manager` (the only service that publishes a host port); if Mia-Platform picks another, use
  `vfs_runnables(action="set_entry", …, entry={service: "flow-manager", port: 3000})`.
- **Image and registry.** The docs name the image `nexus.mia-platform.eu/core/flow-manager` (Mia-Platform security
  page); the Marketplace may list it as `core/flow-manager-service`. Nexus answers 401 without credentials and there is
  no public copy (none on ghcr.io/mia-platform or Docker Hub `miaplatform`, checked 2026-11-05). The person must add
  their Mia-Platform Nexus account in Mia-Platform › Features › Connections, type Docker/OCI, host `nexus.mia-platform.eu` (in
  a shared project, the owner's connection counts), unless the Mia-Platform admin set an organization pull account. If the pull
  still fails with "not found", try the other repository name.
- **Tag.** Pin a version, never `latest`. Current: **2.7.0** (2025-06-10, adds MongoDB 8 support and secrets
  resolution). Check the changelog page (link below) or the Console Marketplace for newer ones.
- **Dependencies in the same compose**: `mongo:8.0` and `apache/kafka:3.9.1` (single-node KRaft). Do not point the
  Flow Manager at Mia-Platform's own managed MongoDB/Kafka from inside compose. `kafka-init` creates both topics before the Flow
  Manager starts (an auto-created topic fails its first send and does not show in Data).
- Config file: kept in the service folder and bind-mounted (`./config/saga.json:...:ro`)
  (it travels to Console Next as a ConfigMap). After editing it, restart the service (`vfs_preview_control`).
- No secrets in this example (local MongoDB and Kafka without auth). With credentials, keep them out of `saga.json`:
  use the file form `{ "type": "file", "path": "/secrets/mongo" }` and provide the file with
  `vfs_env_set(action="set_file", …, provides=…)` (see Configuration in the Mia-Platform rules), never a literal.
- Start: `vfs_get_preview_url(service_name="services/order-saga")`. Logs: `vfs_preview_status(view: logs)`, or
  `vfs_runnables(action="logs", compose_service="flow-manager", tail=200)` for the plugin's own lines (the configuration
  errors are there).
- Other project services reach it at `ORDER_SAGA_FLOW_MANAGER_URL` (also `_HOST`, `_PORT`), e.g. an order API calls
  `POST ${ORDER_SAGA_FLOW_MANAGER_URL}/saga`. Inside the stack, services use `http://flow-manager:3000`, `kafka:9092`,
  `mongodb://mongo:27017`.

## 5. Test it

1. Health: `GET /-/healthz` on the preview link → 200. `GET /machine-definition` → your machine.
2. Create a saga (Mia-Platform's API tab, or `vfs_api_send`):
   `POST /saga` with `{"associatedEntityId": "order-1", "metadata": {"amount": 42, "items": ["book"]}}` → the answer
   holds `sagaId` (prefixed with `SAGA_ID_PREFIX`). Keep it.
3. Check the command: Data › In Docker › Kafka (`vfs_data` gives the `docker: "d-…"` id), then
   `vfs_data(what="kafka", view="messages", topic="order-commands", docker="d-…")`: one message, key = saga id, value
   `{ "messageLabel": "executePayment", "messagePayload": {...the metadata...} }`.
4. Push the event (play the payment service): `vfs_data_preview_write(action="kafka_produce", docker="d-…",
   topic="order-events", raw=true, key="<sagaId>", value={"messageLabel": "paymentExecuted", "messagePayload":
   {"paymentId": "p-1"}})`, show the preview, then `vfs_data_apply_write`. A sent message cannot be undone. With REST
   channels, send `POST /event` with `{"key": "<sagaId>", "value": {"messageLabel": "paymentExecuted", "messagePayload": {"paymentId": "p-1"}}}` instead.
5. Check the saga: Data › In Docker › MongoDB, collection `sagas`
   (`vfs_data(what="table", object="sagas", docker="d-…", mongo_filter={"sagaId": "<sagaId>"})`): `currentState` is
   `orderPaid`, `metadata` has `paymentId`, `history.states`/`history.events` list the steps, and a `shipOrder` command
   is now on `order-commands`.
6. Send `orderShipped` → `currentState: orderShipped`, `isFinal: true`, `businessStateId: 1`. A wrong event (e.g.
   `paymentExecuted` again) is logged as unexpected and ignored. No traces: use its logs and the MongoDB document.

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

For this compose file: `flow-manager` → an `api` Component, `mongo` and `kafka` → `datastore`s (dev only; production
should use the environment's managed MongoDB and Kafka), `kafka-init` → a Job, `saga.json` → a ConfigMap at
`/flow-configuration/saga.json` with `kafka:9092` and `mongodb://mongo:27017/sagas` rewritten to the Service names.

- The `*_HEADER_KEY` variables are carried (not treated as secrets).
- Against a managed Kafka or MongoDB: change `brokers`, `connectionUri` (and add Kafka `authenticationProperties`) in
  `saga.json`, preferably as `{ "type": "file", "path": ... }` pointing to a mounted secret; a password written inside a
  JSON config file is only warned about, not moved to a Secret. Create the topics there; with more replicas, give the
  topics at least as many partitions.
- The image is on `nexus.mia-platform.eu`: add an OCI registry Credential for that host in Console Next.
- Option: Console Next's Catalog may hold the Marketplace Plugin item (`urn:mia-platform-catalog:marketplace.mia-platform.eu:v1:Plugin:<name>`);
  an admin can make a Template from it, which renders a Dockerfile `FROM <its dockerImage>`. Check that it exists first.

## 7. Common errors and fixes

| Symptom | Cause and fix |
|---|---|
| Image pull 401 / unauthorized | No Nexus credentials: add a Docker/OCI connection for `nexus.mia-platform.eu` (section 4). |
| Exits at start with a configuration/schema error | `saga.json` does not validate: a missing `communicationProtocols`/`persistencyManagement`/`machineDefinition`, Kafka with neither `inputTopics` nor `outputTopics`, `inputTopics` without `consumerGroup`, REST without `protocol` or `method`, a `targetState`/`businessStateId`/`channel` that does not exist. Read the log line, fix the file, restart. |
| Exits with an env schema error naming `USERID_HEADER_KEY` (or another `*_HEADER_KEY`) | Set the `custom-plugin-lib` variables of section 2. |
| Kafka connection errors, probes failing, restarts | Brokers unreachable: `brokers` must be `kafka:9092` and `KAFKA_ADVERTISED_LISTENERS` must advertise `kafka:9092`, not `localhost`. Since 2.4.0 the probes depend on Kafka. |
| "This server does not host this topic-partition" | Topic missing: create it in `kafka-init` (or `kafka_create_topic` with `docker`). |
| Event sent, state unchanged, log says unexpected event | The current state has no `outgoingTransitions` entry with that `inputEvent` (or the Kafka key is not the saga id). Unexpected events are ignored; set `settings.throwOnUnexpectedEvents: true` to make `POST /event` answer with an error. |
| Event rejected | `payloadValidationSchema` on that transition did not match `messagePayload`. |
| Nested metadata lost after an event | Merge is first level: a nested object is replaced. Send the whole object, or enable `settings.deepMergeMetadata`. |
| REST command fails | The command target did not answer 2xx, or `endpoint` has a scheme or trailing slash (it is a host; `protocol`, `port`, `path` are separate). |
| `POST /saga` 400 | Body needs both `associatedEntityId` (string) and `metadata` (object), and nothing else. |

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/overview, .../how_it_works, .../configuration, .../changelog (same folder); https://docs.mia-platform.eu/docs/products/console/tutorials/configure-marketplace-components/flow-manager; https://docs.mia-platform.eu/docs/release-notes/security-overview (image name)
