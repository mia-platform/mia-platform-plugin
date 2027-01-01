# Envoy API Gateway: the Console's advanced files and use cases

What Mia-Platform Console (v15) lets you add to the Envoy configuration it generates, with the shapes from the Mia
docs. In the Console these are files of Advanced › `api-gateway-envoy`. In a Mia-Platform sandbox there is no generator: put
the same objects straight into `envoy.yaml` (drop `listener_name` and `order`, which are Console-only properties; a
listener goes under `static_resources.listeners`, a cluster under `static_resources.clusters`, a route under the
listener's `route_config.virtual_hosts[].routes`, an HTTP filter in `http_filters` before the router).

## Rules shared by all files

- Each file is a YAML list of Envoy v3 objects.
- Endpoints, headers, HTTP filters and Lua scripts **must** have `listener_name` (`frontend` = 8080, `backoffice` = 8081).
- Listeners and clusters with the same `name` as a generated one replace it.
- An endpoint replaces a generated one only when its path / prefix / regex is exactly the same. Regex endpoints added
  here may end up in the wrong order and match the wrong requests.
- Route `timeout: 0s` disables the per-route request timeout (15 s when unset) so the listener's
  `stream_idle_timeout` applies (Mia default 60 s; `request_headers_timeout` 30 s; `request_timeout` disabled).

## listeners.yaml

```yaml
- "@type": type.googleapis.com/envoy.config.listener.v3.Listener
  name: custom-listener
  address:
    socket_address:
      protocol: TCP
      address: 0.0.0.0
      port_value: 1234
  filter_chains: []
```

## clusters.yaml

```yaml
- "@type": type.googleapis.com/envoy.config.cluster.v3.Cluster
  name: my-upstream
  connect_timeout: 30s
  type: LOGICAL_DNS
  lb_policy: ROUND_ROBIN
  load_assignment:
    cluster_name: my-upstream
    endpoints:
    - lb_endpoints:
      - endpoint:
          address:
            socket_address:
              address: my-upstream
              port_value: 80
```

An HTTPS upstream (e.g. an identity provider's JWKS) also needs `dns_lookup_family: V4_ONLY` and:

```yaml
  transport_socket:
    name: envoy.transport_sockets.tls
    typed_config:
      '@type': type.googleapis.com/envoy.extensions.transport_sockets.tls.v3.UpstreamTlsContext
      sni: example.auth0.com
      common_tls_context:
        validation_context:
          trusted_ca:
            filename: /etc/ssl/certs/ca-certificates.crt
```

## endpoints.yaml

```yaml
- listener_name: frontend
  match:
    headers:
    - name: ':method'
      string_match:
        safe_regex:
          google_re2: {}
          regex: ^(GET)$
    prefix: /endpoint/route/
  route:
    timeout: 0s
    prefix_rewrite: /route/
    cluster: my-upstream
```

Per-route stream timeout: add `idle_timeout: 120s` under `route` (`0s` disables it for that route).
WebSocket route (cannot be made in the Endpoints section, only here):

```yaml
- listener_name: frontend
  match:
    path: "/websocket-route"
  route:
    timeout: 0s
    cluster: websocket-service
    upgrade_configs:
      upgrade_type: websocket
```

(Envoy's own schema declares `upgrade_configs` as a list; in a plain `envoy.yaml` write
`upgrade_configs: [ { upgrade_type: websocket } ]`.)

## request-headers.yaml / response-headers.yaml

```yaml
- listener_name: frontend
  header:
    key: my-header
    value: header-value
  append: false
```

`append: false` with the same key overwrites an existing header.

## external-authorization.yaml

Replaces the generated ext_authz filter. The generated one calls the Authorization Service at `/auth` and turns its
`mia-*` response headers into dynamic metadata. Shape from the docs (custom headers at the end):

```yaml
- listener_name: frontend
  name: envoy.filters.http.ext_authz
  typed_config:
    '@type': 'type.googleapis.com/envoy.extensions.filters.http.ext_authz.v3.ExtAuthz'
    transport_api_version: V3
    http_service:
      server_uri:
        uri: http://authorization-service
        cluster: authorization-service
        timeout: 10s
      path_prefix: /auth
      authorization_request:
        headers_to_add:
        - key: X-Forwarded-Host
          value: '%REQ(HOST)%'
        - key: Scheme
          value: '%REQ(X-FORWARDED-PROTO)%'
        - key: X-Real-IP
          value: '%REQ(X-ENVOY-EXTERNAL-ADDRESS)%'
        - key: X-Original-URI
          value: '%REQ(:path)%'
        - key: Original-Request-Uri
          value: '%REQ(:path)%'
        - key: Original-Request-Method
          value: '%REQ(:method)%'
        - key: client-type
          value: '%DYNAMIC_METADATA(["mia.metadata","client_type"])%'
        - key: isbackoffice
          value: '%DYNAMIC_METADATA(["mia.metadata","isbackoffice"])%'
        - key: cookie
          value: '%REQ(cookie)%'
        - key: custom-authz-header-1
          value: 'value-1'
      authorization_response:
        dynamic_metadata_from_headers:
          patterns:
          - exact: mia-userid
          - exact: mia-groups
          - exact: mia-allowed
          - exact: mia-userproperties
    failure_mode_allow: false
    include_peer_certificate: true
```

Two differences from the docs page, both required by Envoy's schema: `path_prefix` belongs to `http_service` (the
docs print it inside `server_uri`), and `authorization_response` is a sibling of `authorization_request` (the docs
indent it inside). The page also adds `isbackoffice` twice (from metadata and as `'0'`); keep one. `client-type` and
`isbackoffice` come from Mia's secret-resolution metadata (`mia.metadata`), which a sandbox `envoy.yaml` does not have:
set them as plain values there or leave them out. A custom authorizer needs its own cluster.

## rate-limiter.yaml

Global (an external Rate Limit Service over gRPC; Mia's Marketplace one uses Redis from `REDIS_URL`, default 1000 req/s
per remote address, tuned in the `api-gateway-ratelimit` ConfigMap):

```yaml
- listener_name: frontend
  name: envoy.filters.http.ratelimit
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.ratelimit.v3.RateLimit
    domain: mia_limit
    rate_limited_as_resource_exhausted: true
    rate_limit_service:
      transport_api_version: V3
      grpc_service:
        envoy_grpc:
          cluster_name: custom-rls
```

Local (token bucket, no extra service):

```yaml
- listener_name: frontend
  name: envoy.filters.http.local_ratelimit
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.local_ratelimit.v3.LocalRateLimit
    stat_prefix: http_local_rate_limiter
    token_bucket:
      max_tokens: 1500
      tokens_per_fill: 1250
      fill_interval: 1s
    filter_enabled:
      runtime_key: local_rate_limit_enabled
      default_value: { numerator: 100, denominator: HUNDRED }
    filter_enforced:
      runtime_key: local_rate_limit_enforced
      default_value: { numerator: 100, denominator: HUNDRED }
    response_headers_to_add:
      - append: false
        header: { key: x-local-rate-limit, value: 'true' }
    local_rate_limit_per_downstream_connection: false
```

## on-request-scripts.yaml / on-response-scripts.yaml (Lua)

```yaml
- listener_name: frontend
  body: |
    request_handle:logInfo("Hello from first script.")
```

Scripts run in list order; `request_handle` / `response_handle` are in scope. A library goes in a ConfigMap mounted
in the gateway (e.g. `/etc/lua/lib`) and is loaded with `require('/etc/lua/lib/my-library')`. In the sandbox mount the
`.lua` file as a single file. In a plain `envoy.yaml` a script is an `envoy.filters.http.lua` HTTP filter with
`default_source_code.inline_string` and an `envoy_on_request(request_handle)` function (Envoy docs).

## http-filters.yaml

Any HTTP filter of the Envoy version in use, plus `listener_name` and an optional `order` (default 50). Orders:
`local_ratelimit` 1, `ratelimit` 10, `compressor` 20, `decompressor` 21, default 50, `rbac` 60, `ext_authz` 70,
`router` 100 (must be last). Lua filters added here skip Mia's secret validation.

### JWT authentication (http-filters.yaml)

```yaml
- listener_name: frontend
  name: envoy.filters.http.jwt_authn
  typed_config:
    "@type": type.googleapis.com/envoy.extensions.filters.http.jwt_authn.v3.JwtAuthentication
    providers:
      provider1:
        issuer: my-custom-issuer
        from_headers:
        - name: Authorization
          value_prefix: 'Bearer '
        local_jwks:
          inline_string: '{"keys":[{"kty":"oct","alg":"HS256","k":"{{JWT_TOKEN_SIGN_KEY_BASE64}}"}]}'
        forward: true
        payload_in_metadata: my_payload
        jwt_cache_config:
          jwt_cache_size: 100
    rules:
    - match: { path: /api/sample-route-1 }
    - match: { prefix: /api }
      requires:
        provider_name: provider1
```

A rule with no `requires` lets the route pass without a token. `requires_any.requirements` accepts several providers;
add `allow_missing_or_failed: {}` to run later logic on unauthenticated calls. JWKS can be `local_jwks.filename`
(a mounted file) or `remote_jwks` (`http_uri: {uri, cluster, timeout}`, `cache_duration`), whose cluster must exist.
`{{JWT_TOKEN_SIGN_KEY_BASE64}}` is a Console variable: plain Envoy does not expand it. In the sandbox prefer
`remote_jwks` or a mounted JWKS file; never paste a sign key into `envoy.yaml`. The docs pair this filter with a Lua
script that copies the payload into `mia.metadata` and an ext_authz overwrite (Authorization Service with
`TRUST_MIA_USER_HEADERS`): see the JWT page.

## patches.yaml

Dot-separated paths into a listener; `null` deletes, missing paths are created.

```yaml
- listener_name: frontend
  'filter_chains.0.filters.0.typed_config.stream_idle_timeout': '300s'
  'filter_chains.0.filters.0.typed_config.access_log': null
```

## UDP listener (listeners.yaml + clusters.yaml)

```yaml
- "@type": type.googleapis.com/envoy.config.listener.v3.Listener
  name: udp
  address:
    socket_address: { protocol: UDP, address: 0.0.0.0, port_value: 33333 }
  udp_listener_config:
    downstream_socket_config:
      max_rx_datagram_size: 9000
  listener_filters:
    - name: envoy.filters.udp_listener.udp_proxy
      typed_config:
        "@type": type.googleapis.com/envoy.extensions.filters.udp.udp_proxy.v3.UdpProxyConfig
        stat_prefix: udp_stats
        cluster: udp_cluster
        idle_timeout: 60s
```

plus a `LOGICAL_DNS` cluster `udp_cluster` to `udp-server:33333`. The Mia-Platform preview carries HTTP only: a UDP listener
cannot be tested through the preview link.

Source: https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/extensions ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/jwt-authn ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/websockets ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/timeouts ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/api-gateway-envoy/udp ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/envoy-api-gateway/filters ,
https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/ext_authz/v3/ext_authz.proto
