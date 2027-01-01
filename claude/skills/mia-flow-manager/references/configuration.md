# Flow Manager configuration file, in full

The file named by `CONFIGURATIONS_FILE_PATH` is JSON. A JSON schema is published at
`https://cdn.mia-platform.eu/runtime/flow-manager/<version>/schemas/config.schema.json` (e.g. `.../2.7.0/...`); add
`"$schema"` to the file to get editor validation. The service validates the file at start and refuses to run if it is
invalid. `communicationProtocols`, `persistencyManagement` and `machineDefinition` are required and must not be empty;
`settings` is optional (2.6.0+).

## communicationProtocols

An array of channels. Every channel: `id` (required; states reference it in `outputCommand.channel`), `type`
(required: `kafka` or `rest`), `configurations` (required).

### type: kafka

| Key | Notes |
|---|---|
| `brokers` | Required. Array of `host:port`, or one comma-separated string. 2.7.0+: may be `{ "type": "file", "path": ... }`. |
| `inputTopics` | Topics to consume events from. Required if `outputTopics` is missing. |
| `outputTopics` | Topics to send commands to. Required if `inputTopics` is missing. |
| `consumerGroup` | Consumer group id. Required when `inputTopics` is set. |
| `authenticationProperties` | KafkaJS-compliant object, e.g. `{ "ssl": true, "sasl": { "mechanism": "plain", "username": "...", "password": "..." } }`. 2.7.0+: `ssl.ca`, `ssl.key`, `ssl.passphrase`, `ssl.cert`, `sasl.username`, `sasl.password` accept the file form. |

A channel with `outputTopics` gets a producer; one with `inputTopics` gets a consumer. Commands and events are Kafka
messages with the **saga id as key** and the value:

```json
{ "messageLabel": "the command or event label", "messagePayload": "any JSON" }
```

The key makes all messages of one saga land on the same partition, so ordering holds and the service scales
horizontally up to the number of partitions of the topics.

### type: rest

| Key | Notes |
|---|---|
| `protocol` | Required: `http` or `https`. |
| `endpoint` | Required: the host of the service, no trailing slash. |
| `method` | Required: `POST`, `PUT` or `PATCH`. |
| `path` | Default `/`. |
| `port` | The port. |
| `headers` | Object. 2.7.0+: each value may use the file form. |

Commands are sent as `{{method}} {{protocol}}://{{endpoint}}:{{port}}{{path}}` with body:

```json
{ "key": "<sagaId>", "value": { "messageLabel": "executePayment", "messagePayload": { } } }
```

The Flow Manager expects any 2xx and ignores the response body. Whatever the channels, it exposes `POST /event` to
receive events:

```json
{ "key": "<sagaId>", "value": { "messageLabel": "paymentExecuted", "messagePayload": { } } }
```

(`key` and `value` required, `value.messageLabel` and `value.messagePayload` required, no other properties.)

## persistencyManagement

One object: `type` and `configurations`.

### type: mongo (2.2.0+)

`configurations.connectionUri` (e.g. `mongodb://mongo:27017/sagas`; 2.7.0+ file form allowed) and
`configurations.collectionName`, both required. Writes are a `replaceOne` by saga id of the document:

```json
{
  "sagaId": "...", "currentState": "...", "latestEvent": "...", "associatedEntityId": "...",
  "isFinal": false, "businessStateId": 0, "businessStateDescription": "...",
  "history": { "states": [ { "state", "timestamp", "businessStateId", "businessStateDescription" } ],
               "events": [ { "event", "timestamp", "businessEventId", "businessEventDescription" } ] },
  "metadata": { }
}
```

Reads are a `findOne` returning `currentState`, `metadata`, `history`.

### type: rest

`configurations`: `protocol` (required, `http`|`https`), `endpoint` (required, no trailing slash), `method` (required,
used for insert and update), `path` (default `/`), `port`, `headers` (2.7.0+ file form). Calls:

- upsert: `{{method}} {{protocol}}://{{endpoint}}:{{port}}{{path}}/{{sagaId}}` with the saga body above (without
  `sagaId`; `isFinal` deprecated);
- get: `GET {{protocol}}://{{endpoint}}:{{port}}{{path}}/{{sagaId}}`, which must return `currentState`, `metadata`,
  `history`.

Use it to decouple the Flow Manager from the data store or to post-process metadata before saving.

### type: crud (2.5.0+)

`configurations`: `collectionName` (required, the CRUD collection's URL path), `protocol` (default `http`), `host`
(default `crud-service`), `port` (default 80), `headers` (2.7.0+ file form). Calls:
`POST {{protocol}}://{{host}}:{{port}}/{{collectionName}}/upsert-one?sagaId={{sagaId}}` with `{ "$set": { ...saga } }`,
and `GET .../{{collectionName}}/?sagaId={{sagaId}}`. The CRUD collection needs the docs' saga schema
(`https://docs.mia-platform.eu/docs_files_to_download/flow-manager-service/saga-collection.json`), a **unique index on
`sagaId`**, and default state `PUBLIC` (see the `mia-crud-service` skill for running a CRUD Service in compose).

## machineDefinition

| Key | Notes |
|---|---|
| `initialState` | Required. State id of a new saga. |
| `creationEvent` | Required. A placeholder event name stored at creation (e.g. `__created__`). |
| `states` | Required. Array of states (below). |
| `businessStates` | Required. Array of `{ "id": <usually integer>, "description": "..." }`. |
| `businessEvents` | Optional. Array of `{ "id", "description" }`. |

A state:

| Key | Notes |
|---|---|
| `id` | Required. camelCase name, e.g. `orderPaid`. |
| `description` | Optional. |
| `isFinal` | Required boolean. |
| `businessStateId` | Required; must exist in `businessStates`. |
| `outputCommand` | Optional: the command sent when the saga lands here. `channel` (required, a channel `id`), `label` (required, imperative, e.g. `shipOrder`), `hook` (2.6.0+: `{ "type": "file", "encoding": "plain"|"base64", "content": "<function source>" }`), `sideEffects` (2.6.0+: array of `outputCommand`-like objects sent fire-and-forget). |
| `outgoingTransitions` | Array of `{ "inputEvent", "targetState", "businessEventId"?, "payloadValidationSchema"? (2.6.5+, JSON schema for `messagePayload`) }`. Final states may omit it. |

Command hook signature (2.6.0+): `({ saga, messageLabel }) => ({ payload })`; `payload` becomes the REST body value or
the Kafka message value. Example `content`:
`export default ({ saga, messageLabel }) => { return { payload: { sagaId: saga.sagaId, metadata: saga.metadata } } }`.

Naming: commands imperative (`doPayment`), events past tense (`paymentDone`), error events = command + `Error`
(`doPaymentError`).

## settings (2.6.0+)

```json
"settings": {
  "deepMergeMetadata": { "enabled": true,
    "hook": { "type": "file", "encoding": "plain",
              "content": "export default (objValue, srcValue) => { return objValue.concat(srcValue) }" } },
  "throwOnUnexpectedEvents": true
}
```

- `deepMergeMetadata.enabled` (default false): merge event metadata deeply (Lodash `mergeWith`; `hook` is the customizer).
  Without it the merge is first level: `{a:{x:1}}` + `{a:{y:2}}` = `{a:{y:2}}`.
- `throwOnUnexpectedEvents` (2.6.5+): an event not listed in the current state's transitions throws, so `POST /event`
  answers with an error instead of logging and ignoring it.

## Secrets resolution (2.7.0+)

These properties accept either a string or `{ "type": "file", "path": "/path/in/container" }` (the file content is
read at start): Mongo `connectionUri`, REST and CRUD persistency `headers`, Kafka `brokers`, REST channel `headers`, and
the Kafka `authenticationProperties` keys listed above. In the Mia-Platform Console, plain strings may also be
`{{ENV_NAME}}` placeholders that the Console interpolates at deploy time; outside the Console (Mia-Platform sandbox, Console
Next) nothing replaces them, so use literals without secrets or the file form.

## Invalid examples (from the docs' troubleshooting)

- Kafka channel with `brokers` only: needs `inputTopics` or `outputTopics`.
- Kafka channel with `inputTopics` and no `consumerGroup`.
- REST channel without `protocol`.
- REST channel without `method`.

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/configuration,
https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/how_it_works,
https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/changelog
