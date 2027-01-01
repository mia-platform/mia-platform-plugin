---
name: mia-api-gateway-envoy
description: Load when the person wants Mia-Platform's Envoy API Gateway (api-gateway-envoy, "Envoy gateway", envoyproxy/envoy, envoy.yaml, listeners/clusters/routes, ext_authz with the Authorization Service, jwt_authn, Console advanced files listeners.yaml / clusters.yaml / endpoints.yaml / patches.yaml) in a Mia-Platform sandbox, or asks to replace the NGINX API Gateway, debug "no healthy upstream" / 404 route not found, or publish an Envoy gateway to Console Next.
---

# Mia-Platform Envoy API Gateway in a Mia-Platform sandbox

## 1. What it is, when to use it

- Mia-Platform's API Gateway is the single entry point of a project: it routes each request to the right service and asks
  the Authorization Service whether the caller may pass. Two variants exist in the Marketplace:
  - **NGINX API Gateway** (the older one): `nginx.conf` maps, `maps.conf`, `server-extension.conf`.
  - **Envoy API Gateway** (Marketplace component `api-gateway-envoy`): Envoy, configured with YAML/JSON. The docs list
    lower latency under load, JWT validation (`jwt_authn`), many HTTP filters, Lua scripts.
- Use Envoy when the app needs one front door for several services (route `/api/orders` to one, `/api/users` to
  another), JWT checks at the edge, rate limits, header rules, WebSockets or UDP.
- Do not use it for a single service (call it directly), or when the project is already on the NGINX gateway and the
  person did not ask to switch (switching means migrating its extensions by hand, the docs say).
- Requirements from the docs: Envoy **v1.21.1 or later**; Authorization Service **2.4.0 or later** with Envoy (older
  versions answer 404 on every route).

## 2. How Mia configures it

**The image.** Mia does not ship its own Envoy build. The Marketplace item runs the upstream image
`envoyproxy/envoy:<version>` (on Mia's clusters through the Nexus pull-through cache
`nexus.mia-platform.eu/cache/envoyproxy/envoy`). In the sandbox use Docker Hub directly: **`envoyproxy/envoy:v1.36.13`**
(public, no account). Mia-Platform's own charts run the v1.36 line (`v1.36.2`); take the newest
`v1.36.x` patch from https://hub.docker.com/r/envoyproxy/envoy/tags. Never `latest`, never a `dev-` tag. The image starts
`envoy -c /etc/envoy/envoy.yaml` by default, so mounting that one file is enough.

**What the Console generates.** In Mia-Platform Console (v15) you do not write Envoy config by hand: the Console builds
it from the project's Endpoints and Microservices and puts it in the ConfigMap `api-gateway-envoy-config`, mounted at
`/etc/envoy` (the Marketplace item starts Envoy with `-c /etc/envoy/envoy.json`). The split is:

| Part | What it holds |
|---|---|
| Listeners (LDS) | `frontend` on **8080** (application traffic) and `backoffice` on **8081** (backoffice). Each has a filter chain: the HTTP connection manager with the routes and the HTTP filters. |
| Clusters (CDS) | One upstream cluster per microservice: its service name and port. |
| Routes | One per Console endpoint: `match` (path / prefix / regex, method header) → `route.cluster`, with a `prefix_rewrite` to the service's base path. |
| Admin | Port **9901**; Prometheus metrics at `/stats/prometheus` (ServiceMonitor: path `/stats/prometheus`, port 9901, interval 60s). |

Default HTTP filters and their order (lower runs first): `local_ratelimit` 1, `ratelimit` 10, `compressor` 20,
`decompressor` 21, custom default 50, `rbac` 60, `ext_authz` 70, `router` 100 (always last). `ext_authz` is added
automatically when the Authorization Service is in the project. A secret-resolution step reads the client key from the
`secret` / `client-key` header or `mia_client_key` cookie (wrong key → 403 on every route).

**Advanced mode** (Console › Advanced › `api-gateway-envoy`) takes YAML lists in these files: `listeners.yaml`,
`clusters.yaml`, `endpoints.yaml`, `request-headers.yaml` / `response-headers.yaml`, `external-authorization.yaml`,
`rate-limiter.yaml`, `http-filters.yaml`, `on-request-scripts.yaml` / `on-response-scripts.yaml`, `patches.yaml`.
Endpoints, headers, HTTP filters and Lua scripts **must** carry `listener_name` (`frontend` / `backoffice`). Those
files exist only in the Console; in a sandbox you write their content straight into `envoy.yaml`. The doc shapes of
every file, ext_authz, JWT, timeouts, WebSockets and UDP: [references/console-envoy-config.md](references/console-envoy-config.md)
(read it when the person brings Console extension files, wants JWT/ext_authz/rate limits, or a use case from the docs).

Only Envoy's **v3** API exists (`type.googleapis.com/envoy.config.listener.v3.Listener`,
`...http_connection_manager.v3.HttpConnectionManager`, ...). Envoy does not expand `${VAR}` or `{{VAR}}` inside its
config; `{{JWT_TOKEN_SIGN_KEY_BASE64}}` in the docs is a Console interpolation.

## 3. Minimal working example

`services/gateway/compose.yaml` (the gateway and its upstreams; Console Next delivers them all, see section 6):

```yaml
services:
  envoy:
    image: envoyproxy/envoy:v1.36.13
    ports:
      - "8080:8080"
    volumes:
      - ./envoy.yaml:/etc/envoy/envoy.yaml:ro
    depends_on:
      - echo
  echo:
    image: hashicorp/http-echo:1.0.0
    command: ["-listen=:5678", "-text=hello from echo"]
```

`services/gateway/envoy.yaml`:

```yaml
static_resources:
  listeners:
    - name: frontend
      address:
        socket_address: { address: 0.0.0.0, port_value: 8080 }
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                stat_prefix: frontend
                access_log:
                  - name: envoy.access_loggers.stdout
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.access_loggers.stream.v3.StdoutAccessLog
                route_config:
                  name: frontend
                  virtual_hosts:
                    - name: all
                      domains: ["*"]
                      routes:
                        - match: { prefix: /echo/ }
                          route: { cluster: echo, prefix_rewrite: /, timeout: 0s }
                        - match: { path: /healthz }
                          direct_response: { status: 200, body: { inline_string: "ok" } }
                http_filters:
                  # Optional: ask Mia's Authorization Service first (shape from the Mia docs). Needs the
                  # authorization-service compose service and the cluster below; ext_authz must stay before the router.
                  # - name: envoy.filters.http.ext_authz
                  #   typed_config:
                  #     "@type": type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz
                  #     transport_api_version: V3
                  #     http_service:
                  #       server_uri: { uri: http://authorization-service, cluster: authorization-service, timeout: 10s }
                  #       path_prefix: /auth
                  #       authorization_request:
                  #         headers_to_add:
                  #           - { key: Original-Request-Uri, value: "%REQ(:path)%" }
                  #           - { key: Original-Request-Method, value: "%REQ(:method)%" }
                  #           - { key: isbackoffice, value: "0" }
                  #       authorization_response:
                  #         dynamic_metadata_from_headers:
                  #           patterns: [ { exact: mia-userid }, { exact: mia-groups }, { exact: mia-allowed } ]
                  #     failure_mode_allow: false
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
    - name: echo
      connect_timeout: 5s
      type: STRICT_DNS
      lb_policy: ROUND_ROBIN
      load_assignment:
        cluster_name: echo
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address: { address: echo, port_value: 5678 }
    # - name: authorization-service
    #   connect_timeout: 5s
    #   type: STRICT_DNS
    #   load_assignment:
    #     cluster_name: authorization-service
    #     endpoints: [ { lb_endpoints: [ { endpoint: { address: { socket_address: { address: authorization-service, port_value: 3000 } } } } ] } ]

admin:
  address:
    socket_address: { address: 127.0.0.1, port_value: 9901 }
```

The admin listens on the container's loopback only: never `0.0.0.0` with a published port (it can drain listeners and
dump the whole config). A CRUD Service upstream, an Authorization Service in the stack, and a temporary admin route for
debugging: [references/examples.md](references/examples.md).

## 4. Run it in the Mia-Platform sandbox

1. Needs the plan's "Docker in the sandbox". The gateway is a service of its own: `services/gateway/` with
   `compose.yaml` and `envoy.yaml` (never at the project root, never in `brain/`).
2. With only `image:` services the stack is not auto-detected; set the builder once:
   `vfs_how_it_runs(action="set", service="gateway", builder="compose:compose.yaml")`.
3. The preview opens the compose service that publishes a host port: here `envoy` on 8080. If another one also publishes
   a port, choose it: `vfs_runnables(action="set_entry", entry={service: "envoy", port: 8080})`.
4. Upstreams go in the **same** compose file and are addressed by their compose name (`echo:5678`,
   `crud-service:3000`). Put their stores (MongoDB `mongo:8.0`, Redis) there too; Mia-Platform shows them in Data › In Docker.
5. Config files: one bind mount per file (`./envoy.yaml:/etc/envoy/envoy.yaml:ro`, `./lua/my-lib.lua:/etc/lua/lib/my-lib.lua:ro`).
   Console Next delivers file and folder mounts as ConfigMaps.
6. Registry: `envoyproxy/envoy` and `hashicorp/http-echo` are public on Docker Hub. Mia images on
   `nexus.mia-platform.eu/core/...` (Authorization Service, CRUD Service from Nexus) answer 401 without an account: the
   person adds a Docker/OCI connection for host `nexus.mia-platform.eu` with their Mia-Platform customer credentials
   (Mia-Platform › Features › Connections; in a shared project the owner's). The CRUD Service is also public at
   `ghcr.io/mia-platform/crud-service:7.2.5`.
7. Secrets (a JWT sign key, a Redis password) never as compose literals: `vfs_env_set(service="gateway", name, value,
   secret=true)` and `${NAME}` in compose (`environment:` of the service that reads it; Envoy itself reads no env vars).
8. Start: `vfs_get_preview_url(service_name="services/gateway")`. Logs: `vfs_runnables(action="logs", compose_service="envoy",
   tail=200)` or `vfs_preview_status(view: logs)`. Envoy exits at start on any config error and says why in the first lines.
9. Other project services reach the gateway at `GATEWAY_ENVOY_URL` (folder `gateway`, compose service `envoy`; also
   `_HOST`, `_PORT`). A frontend calls it through the preview helper with `BACKEND_SERVICE = 'services/gateway'`.

## 5. Test it

- The preview proxy strips `/api/preview/<project>/services/gateway/proxy`, so Envoy sees `/echo/...`.
  `vfs_api_send(service="services/gateway", method="GET", path="/echo/")` → 200 `hello from echo`;
  `path="/healthz"` → 200 `ok`; `path="/nope"` → 404 with an empty body (no route: flag `NR` in the access log).
- Every request leaves one access-log line (`vfs_runnables(action="logs", compose_service="envoy")`): method, path,
  status, **response flags** (`NR` no route, `UH` no healthy upstream, `UF` upstream connection failure, `UT` upstream
  timeout, `UAEX` denied by ext_authz), upstream host.
- With ext_authz on: a call without credentials should get the Authorization Service's 401/403; check its logs too.
- Admin views (`/clusters`, `/config_dump`, `/stats`) are on 127.0.0.1:9901, unreachable from outside the container.
  To read them in the sandbox add the temporary debug route from [references/examples.md](references/examples.md)
  (`/__envoy/clusters` → admin) and remove it before publishing. `/clusters` shows each endpoint's `health_flags` and
  `cx_connect_fail`; `/config_dump` shows what Envoy really loaded.
- Data tab: the stores in the stack show under In Docker (`docker: "d-…"` in the data tools).

## 6. Deliver to Console Next (Publish → Mia-Platform Console)

- `services/gateway` has no Dockerfile and its compose file runs two or more images, so Console Next delivers it **as a
  whole stack** (its decision 29): one Component per compose service. `envoy` (it publishes a port) → an `api`
  Component; `echo`, `crud-service`, `authorization-service` (`expose:` only) → `worker`s; `mongo`, Redis → `datastore`s
  (one replica, a PersistentVolumeClaim, a generated credentials Secret; dev only, the review says production should
  use a managed one). Order from `depends_on`.
- Carried: `entrypoint`/`command`, `healthcheck`, `mem_limit`, file and folder mounts from anywhere in the project
  (`envoy.yaml`, Lua files → ConfigMaps; text, 256 KiB a file, 512 KiB a folder). Secret-looking variables that are not
  a data store's password are left out (set them in Console Next); the review lists everything left out.
- **Cluster addresses**: compose names in `envoy.yaml` (`address: crud-service`, `echo:5678`) are rewritten to the
  Kubernetes Service names, and every Service keeps the compose port numbers, so the clusters keep working unchanged.
- **Registry**: Docker Hub needs nothing. An image on `nexus.mia-platform.eu` (Authorization Service,
  `nexus.mia-platform.eu/cache/envoyproxy/envoy`) needs an OCI registry Credential for that host in Console Next; the
  deploy writes the pull Secret from it.
- Option: Console Next's Catalog may hold the Marketplace Plugin item
  `urn:mia-platform-catalog:marketplace.mia-platform.eu:v1:Plugin:api-gateway-envoy`; an admin can make a Template from it
  (Templates › from a Catalog item). Only if it is set up there.

## 7. Common errors

| Symptom | Cause and fix |
|---|---|
| 503 `no healthy upstream` (flag `UH`) | The cluster has no reachable endpoint: wrong DNS name (use the compose service name, not `localhost`), upstream not started, or `type: STATIC` with a hostname (STATIC takes IPs; use `STRICT_DNS` or `LOGICAL_DNS`). |
| 503 `upstream connect error ... connection failure` (`UF`) | Wrong `port_value` (the container port in compose, e.g. 5678, 3000) or the upstream crashed: read its logs. |
| 404 empty body (`NR`, route not found) | No `match` fits: compare the path in the access log with your prefixes; `prefix: /echo/` does not match `/echo`. Check `domains: ["*"]`. Console endpoints with the same path override generated ones only if identical. |
| 404 on every route with the Authorization Service | Authorization Service older than 2.4.0 (Mia docs troubleshooting). Upgrade it. |
| 403 on every route | ext_authz denied (`UAEX`), the authz cluster is missing with `failure_mode_allow: false`, or a wrong client key in the secret-resolution step. |
| 504 after 15 s (`UT`) | Default route timeout. Set `timeout: 0s` on the route and tune `idle_timeout` / `stream_idle_timeout` (Mia default 60 s). |
| Envoy exits at start: `unknown field`, `Unable to parse JSON as proto` | A key at the wrong level or a typo; `authorization_response` is a sibling of `authorization_request` under `http_service`. |
| `envoy.api.v2...` / `deprecated v2 API` | Only v3 type URLs work; rewrite `@type` with `.v3.`. |
| `router` filter not last / filters ignored | `envoy.filters.http.router` must be the last HTTP filter. |
| Works in Mia-Platform, 503 after Publish | Cluster addresses are compose names; in Kubernetes they must be Service names and ports. |

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/envoy-api-gateway/overview ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/envoy-api-gateway/filters ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/extensions ,
https://www.envoyproxy.io/docs/envoy/latest/configuration/configuration
