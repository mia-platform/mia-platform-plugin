# Swagger Aggregator: complete example for the Mia-Platform sandbox

Two variants of one service folder, `services/api-docs/`:
- **A. URL sources**: the aggregator downloads each service's document over HTTP inside the compose. Closest to
  production; the URLs must be changed for Console Next.
- **B. File sources**: the specs are files mounted on the aggregator itself. Fewer moving parts, and it is delivered to
  Console Next as is.

Image: `nexus.mia-platform.eu/core/swagger-aggregator:3.9.6` (latest in the changelog on 2025-07-25; re-check the
changelog page). It needs a Docker/OCI connection for `nexus.mia-platform.eu` in Mia-Platform.

## Files common to both

`services/api-docs/specs/orders.json`

```json
{
  "openapi": "3.0.3",
  "info": { "title": "Orders", "version": "1.0.0" },
  "paths": {
    "/": {
      "get": {
        "operationId": "listOrders",
        "tags": ["orders"],
        "responses": { "200": { "description": "The orders" } }
      }
    },
    "/{id}": {
      "get": {
        "operationId": "getOrder",
        "tags": ["orders"],
        "parameters": [ { "name": "id", "in": "path", "required": true, "schema": { "type": "string" } } ],
        "responses": { "200": { "description": "One order" }, "404": { "description": "Not found" } }
      }
    }
  }
}
```

`services/api-docs/specs/catalog.json`

```json
{
  "openapi": "3.0.3",
  "info": { "title": "Catalog", "version": "1.0.0" },
  "paths": {
    "/products": {
      "get": {
        "operationId": "listProducts",
        "tags": ["catalog"],
        "responses": { "200": { "description": "The products" } }
      }
    }
  }
}
```

Keep `operationId` unique across all specs.

## A. URL sources

`services/api-docs/compose.yaml`

```yaml
services:
  swagger-aggregator:
    image: nexus.mia-platform.eu/core/swagger-aggregator:3.9.6
    ports:
      - "3000:3000"
    environment:
      HTTP_PORT: "3000"
      LOG_LEVEL: info
      CONFIG_FILE_PATH: /home/node/app/configs/config.json
    volumes:
      - ./config/swagger-aggregator.json:/home/node/app/configs/config.json:ro
    depends_on:
      - orders-docs
      - catalog-docs
  orders-docs:
    image: nginx:1.27-alpine
    volumes:
      - ./specs/orders.json:/usr/share/nginx/html/openapi.json:ro
  catalog-docs:
    image: nginx:1.27-alpine
    volumes:
      - ./specs/catalog.json:/usr/share/nginx/html/openapi.json:ro
```

`services/api-docs/config/swagger-aggregator.json`

```json
{
  "title": "Shop API",
  "description": "All the Shop services in one document.",
  "version": "1.0.0",
  "services": [
    { "type": "url", "url": "http://orders-docs/openapi.json", "prefix": "/orders" },
    { "type": "url", "url": "http://catalog-docs/openapi.json", "prefix": "/catalog" }
  ],
  "baseSwagger": {
    "swagger": "2.0",
    "consumes": ["application/json"],
    "produces": ["application/json"]
  }
}
```

With real services in the same compose, replace each nginx service with the service itself and point `url` at its
document, e.g. a Fastify service with `@fastify/swagger` (route prefix `/documentation`):
`{ "type": "url", "url": "http://orders:3000/documentation/json", "prefix": "/orders" }`. Note: Console Next delivers a
compose stack only when nothing in it has `build:` (decision 29); keep services you build in their own folders.

## B. File sources (delivers to Console Next unchanged)

`services/api-docs/compose.yaml`

```yaml
services:
  swagger-aggregator:
    image: nexus.mia-platform.eu/core/swagger-aggregator:3.9.6
    ports:
      - "3000:3000"
    environment:
      HTTP_PORT: "3000"
      LOG_LEVEL: info
      CONFIG_FILE_PATH: /home/node/app/configs/config.json
    volumes:
      - ./config/swagger-aggregator.json:/home/node/app/configs/config.json:ro
      - ./specs/orders.json:/home/node/app/specs/orders.json:ro
      - ./specs/catalog.json:/home/node/app/specs/catalog.json:ro
```

`services/api-docs/config/swagger-aggregator.json`

```json
{
  "title": "Shop API",
  "description": "All the Shop services in one document.",
  "version": "1.0.0",
  "services": [
    { "type": "file", "path": "/home/node/app/specs/orders.json", "prefix": "/orders" },
    { "type": "file", "path": "/home/node/app/specs/catalog.json", "prefix": "/catalog" }
  ],
  "baseSwagger": {
    "swagger": "2.0",
    "consumes": ["application/json"],
    "produces": ["application/json"]
  }
}
```

Console Next carries file and folder mounts as ConfigMaps (text, 256 KiB a file, 512 KiB a folder). The docs do not
say whether a relative `path` resolves against the working directory; use absolute container paths.

## Start and check

```text
vfs_how_it_runs(action="set", service="api-docs", builder="compose:compose.yaml")
vfs_get_preview_url(service_name="services/api-docs")
vfs_runnables(action="logs", ..., compose_service="swagger-aggregator", tail=200)
vfs_api_send(service="services/api-docs", method="GET", path="/openapi/v3/json")
```

```bash
curl -s "<preview>/openapi/v3/json" | jq '.info, (.paths | keys)'
# expected keys: "/catalog/products", "/orders/", "/orders/{id}" (exact trailing slash handling: check the output)
curl -s "<preview>/openapi/v3-1/yaml" | head
curl -s "<preview>/openapi/v3/subswaggers/"
curl -s -o /dev/null -w "%{http_code}\n" "<preview>/-/healthz"
```

## Optional additions

Only `includePaths` from orders, renamed with a custom tag, plus a sub-swagger of read-only routes:

```json
{
  "type": "url",
  "url": "http://orders-docs/openapi.json",
  "prefix": "/orders",
  "excludePaths": [ { "path": "/{id}", "verb": "get" } ],
  "transformPaths": { "/": [ { "path": "/all", "tags": ["Orders (public)"] } ] }
}
```

```json
"subswaggers": {
  "/read-only.json": { "name": "Read only", "tagName": "Read only", "expression": "'GET' === method" }
}
```

Then `GET <preview>/openapi/v3/read-only.json`.

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/configuration ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/apis ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/changelog ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/swagger-aggregator/configuration
