# Flow Manager examples: REST variant and command executors

## REST-only variant (no Kafka)

Same order saga as in SKILL.md, but commands are HTTP calls and events come back on `POST /event`. Good for a first try
or when the project has no Kafka. Folder `services/order-saga/`.

`config/saga.json`:

```json
{
  "communicationProtocols": [
    { "id": "payments", "type": "rest", "configurations": {
      "protocol": "http", "endpoint": "payment-stub", "port": 5678, "path": "/execute-payment", "method": "POST" } },
    { "id": "shipping", "type": "rest", "configurations": {
      "protocol": "http", "endpoint": "payment-stub", "port": 5678, "path": "/ship-order", "method": "POST" } }
  ],
  "persistencyManagement": { "type": "mongo",
    "configurations": { "connectionUri": "mongodb://mongo:27017/sagas", "collectionName": "sagas" } },
  "machineDefinition": {
    "initialState": "orderCreated",
    "creationEvent": "__created__",
    "states": [
      { "id": "orderCreated", "isFinal": false, "businessStateId": 0,
        "outputCommand": { "channel": "payments", "label": "executePayment" },
        "outgoingTransitions": [
          { "inputEvent": "paymentExecuted", "targetState": "orderPaid" },
          { "inputEvent": "executePaymentError", "targetState": "orderFailed", "businessEventId": 1 } ] },
      { "id": "orderPaid", "isFinal": false, "businessStateId": 0,
        "outputCommand": { "channel": "shipping", "label": "shipOrder" },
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
  },
  "settings": { "throwOnUnexpectedEvents": true }
}
```

`compose.yaml` (`payment-stub` answers 200 to every request, standing in for the real services):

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
    depends_on: [mongo, payment-stub]
  mongo:
    image: mongo:8.0
    volumes: [mongo-data:/data/db]
  payment-stub:
    image: hashicorp/http-echo:1.0.0
    command: ["-listen=:5678", "-text=ok"]
volumes:
  mongo-data:
```

Test: `POST /saga` → saga in `orderCreated` (the stub got `executePayment`, see `vfs_runnables(action="logs",
compose_service="payment-stub")`); then `POST /event` with
`{"key": "<sagaId>", "value": {"messageLabel": "paymentExecuted", "messagePayload": {"paymentId": "p-1"}}}` → `orderPaid`;
then `orderShipped` → final. With `throwOnUnexpectedEvents`, a wrong label answers with an error.

To use a real project service instead of the stub, put it in the same compose (`build: ../payments`) and set
`endpoint` to its compose service name. For delivery, `endpoint`/`port` must be changed to the target's service names.

## Writing a command executor

A service that takes part in the saga:

1. receives the command: on Kafka, a message on the commands topic with key = saga id and value
   `{ messageLabel, messagePayload }` (the payload holds the saga metadata, or what the command `hook` built); on REST, a
   request with body `{ key, value: { messageLabel, messagePayload } }`, answering 2xx at once;
2. does its work (needs nothing from the database: the metadata travels with the command);
3. replies with an event: the success label (`paymentExecuted`) or the error label (`executePaymentError`), with only
   the NEW metadata in `messagePayload` (it is merged into the saga's metadata). On Kafka: same key, to the events topic.
   On REST: `POST <flow-manager>/event`.

Inside the compose stack the executor reaches the Flow Manager at `http://flow-manager:3000` and Kafka at `kafka:9092`.
In Node.js, Mia-Platform's Flow Manager Client library (Kafka) does the consume/produce plumbing.

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/configuration,
https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/how_it_works,
https://docs.mia-platform.eu/docs/runtime-components/plugins/flow-manager-service/flow_manager_client,
https://docs.mia-platform.eu/docs/runtime-components/libraries/flow-manager-client/overview
