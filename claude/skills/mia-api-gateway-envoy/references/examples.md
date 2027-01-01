# Envoy gateway examples for the Mia-Platform sandbox

All snippets extend the minimal `services/gateway/envoy.yaml` of SKILL.md. Indentation follows that file: routes go
under `virtual_hosts[0].routes`, clusters under `static_resources.clusters`. Check a file before starting it by reading
the first lines of the Envoy logs: Envoy refuses the whole file on any error.

## A CRUD Service behind the gateway

Compose (the gateway, the upstream and its store):

```yaml
services:
  envoy:
    image: envoyproxy/envoy:v1.36.13
    ports:
      - "8080:8080"
    volumes:
      - ./envoy.yaml:/etc/envoy/envoy.yaml:ro
    depends_on:
      - crud-service
  crud-service:
    image: ghcr.io/mia-platform/crud-service:7.2.5
    # environment, collections and MONGODB_URL: configure them as the CRUD Service docs say
    # (https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/overview_and_usage).
    depends_on:
      - mongo
  mongo:
    image: mongo:8.0
```

Route and cluster (the CRUD Service listens on 3000 in this compose; on Mia's clusters its Kubernetes Service usually
answers on 80):

```yaml
# routes
- match: { prefix: /api/books/ }
  route: { cluster: crud-service, prefix_rewrite: /books/, timeout: 0s }
```

```yaml
# clusters
- name: crud-service
  connect_timeout: 5s
  type: STRICT_DNS
  lb_policy: ROUND_ROBIN
  load_assignment:
    cluster_name: crud-service
    endpoints:
      - lb_endpoints:
          - endpoint:
              address:
                socket_address: { address: crud-service, port_value: 3000 }
```

Try: `vfs_api_send(service="services/gateway", method="GET", path="/api/books/")`, then a POST with a JSON body.
The MongoDB shows in Data › In Docker.

## Method-restricted route (the shape the Console generates)

From the Mia docs (endpoints extension): match the HTTP method with a header matcher on `:method`.

```yaml
- match:
    prefix: /endpoint/route/
    headers:
      - name: ':method'
        string_match:
          safe_regex:
            google_re2: {}
            regex: ^(GET)$
  route:
    timeout: 0s
    prefix_rewrite: /route/
    cluster: my-upstream
```

## Mia's Authorization Service in the stack

The image is on Nexus (`nexus.mia-platform.eu/core/authorization-service:<version>`, 2.4.0 or later for Envoy; the
current tag is on its changelog page). It needs a Docker/OCI connection for `nexus.mia-platform.eu`. It listens on
`HTTP_PORT` (default 3000) and needs at least `CONFIGURATION_PATH`, `CONFIGURATION_FILE_NAME`, `BACKOFFICE_HEADER_KEY`,
`CLIENT_TYPE_HEADER_KEY`, and `USERINFO_URL` unless `TRUST_MIA_USER_HEADERS=true`
(https://docs.mia-platform.eu/docs/runtime-components/plugins/authorization-service/configuration). Mount its config file. Then uncomment the ext_authz filter and the `authorization-service` cluster in the minimal
`envoy.yaml`. In the same compose file it is delivered with the gateway as its own Component (Console Next stack delivery); it needs an
OCI registry Credential for `nexus.mia-platform.eu` in Console Next. An older Console Next also drops `BACKOFFICE_HEADER_KEY` and `CLIENT_TYPE_HEADER_KEY`
(their names contain `KEY`): check them on the Component after delivery.

## Temporary admin route (debugging only)

The admin stays on `127.0.0.1:9901`. To read `/clusters`, `/config_dump` or `/stats` through the preview, add a cluster
that points at the admin and a route that rewrites `/__envoy/` to `/`. **Remove both before Publish**: the admin can
drain listeners and shows the whole configuration.

```yaml
# routes (put it first)
- match: { prefix: /__envoy/ }
  route: { cluster: envoy-admin, prefix_rewrite: / }
```

```yaml
# clusters
- name: envoy-admin
  connect_timeout: 1s
  type: STATIC
  load_assignment:
    cluster_name: envoy-admin
    endpoints:
      - lb_endpoints:
          - endpoint:
              address:
                socket_address: { address: 127.0.0.1, port_value: 9901 }
```

Then `vfs_api_send(service="services/gateway", path="/__envoy/clusters")` (each endpoint with `health_flags`,
`cx_connect_fail`), `path="/__envoy/config_dump"` (the loaded config), `path="/__envoy/stats?filter=upstream_rq"`.

## Access log with readable fields

The default stdout format prints, after the status code, the response flags (`-` when none, `NR`, `UH`, `UF`, `UT`,
`UAEX`, ...). To print only what matters:

```yaml
access_log:
  - name: envoy.access_loggers.stdout
    typed_config:
      "@type": type.googleapis.com/envoy.extensions.access_loggers.stream.v3.StdoutAccessLog
      log_format:
        text_format_source:
          inline_string: "%REQ(:METHOD)% %REQ(X-ENVOY-ORIGINAL-PATH?:PATH)% %RESPONSE_CODE% %RESPONSE_FLAGS% %UPSTREAM_CLUSTER% %UPSTREAM_HOST% %DURATION%ms\n"
```

In the Console the access log lives in the listener's HTTP connection manager; the docs show removing it with
`patches.yaml` (`'filter_chains.0.filters.0.typed_config.access_log': null`).

Source: https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/extensions ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/authorization-service/configuration ,
https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage ,
https://www.envoyproxy.io/docs/envoy/latest/operations/admin
