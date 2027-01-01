# Swagger Aggregator configuration reference

The file named by `CONFIG_FILE_PATH`. The docs show it as a JS module (`module.exports = {…}`); Mia-Platform Console
writes it as JSON (`swagger-aggregator.json`), and JSON is what to use in Mia-Platform. Validate it before starting: the
service does not start correctly with an invalid file.

## JSON schema (summary of the downloadable schema)

The docs link `swagger-aggregator-config.jsonschema.js`. Its rules:

- The root is `oneOf` two shapes, both `additionalProperties: false`:
  - required `title`, `description`, `version`, `services`, `baseSwagger`; or
  - required `title`, `descriptionMarkdownFilePath`, `version`, `services`, `baseSwagger` (`description` also allowed).
- Allowed root properties: `title`, `description`, `descriptionMarkdownFilePath`, `version`, `services`, `prefix`,
  `baseSwagger`, `securityInfo`, `subswaggers`.
- `apiPortalConfig` (added in 3.9.0) is documented on the configuration page but is NOT in the downloadable schema; the
  service accepts it from 3.9.0. Do not run the downloaded schema as a strict gate when the file uses it.
- `prefix` (root and per service): string matching `^\/`.
- `services[]`: `oneOf` a `url` item or a `file` item:
  - `url`: required `type` (`"url"`), `url` (string), `prefix`; optional `includePaths`, `excludePaths`, `transformPaths`.
  - `file`: required `type` (`"file"`), `path` (string), `prefix`; same optional keys.
- `includePaths` / `excludePaths`: arrays of `{ "path": string (required), "verb": one of options, get, post, head,
  patch, put, delete, trace, connect }`.
- `transformPaths`: object; each key is an original path, each value an array of
  `{ "path": string, "tags": [string], "verbsToTransform": [verb] }` (no other keys).
- `baseSwagger`: object, required `swagger` (string), any other keys allowed.
- `subswaggers`: object; keys match `^/.+.json$`; each value requires `name` and `expression` (strings).
  The Console docs also use `tagName`.
- `securityInfo`: object of objects. Not described in the docs.

## General information

- `title`, `version`: become `info.title` and `info.version` of the merged document (the API Portal shows the version
  as the grey badge next to the title).
- `description`: plain string. `descriptionMarkdownFilePath`: path of a Markdown file whose content replaces the
  description in the UI. Mount that file too.
- `prefix`: prepended to every path of every service. With root `"/your-prefix"` and a service `"/second-prefix"`, that
  service's routes get `/your-prefix/second-prefix`.

## Services

```json
{
  "type": "url",
  "url": "http://petstore.swagger.io/v2/swagger.json",
  "prefix": "/foo",
  "includePaths": [
    { "path": "/pathToInclude-1" },
    { "path": "/pathToInclude-2", "verb": "get" }
  ],
  "excludePaths": [
    { "path": "/pathToInclude-1/pathToExclude-1" }
  ]
}
```

- `type: "url"` downloads the document from `url`; `type: "file"` reads it from `path` (the file must be mounted in the
  aggregator container; YAML and JSON both work).
- `prefix` is required. `"/"` adds no prefix.
- Filters: `includePaths` is applied first, then `excludePaths`.
  - Without `verb`: the path and every sub-path match (`/pathToInclude-1/clients` is included).
  - With `verb`: only that exact path with that verb (`/pathToInclude-2` GET in; `/pathToInclude-2` POST out;
    `/pathToInclude-2/customers` GET out).
  - Paths may use `{param}` or `:param` (fixed in 3.4.12).

### transformPaths

```json
{
  "type": "url",
  "url": "http://petstore.swagger.io/v2/swagger.json",
  "prefix": "/foo",
  "transformPaths": {
    "/myPath": [
      { "path": "/my-path", "tags": ["Custom Tag"], "verbsToTransform": ["get", "post"] },
      { "path": "/my-path2", "tags": ["Some other custom tag"] }
    ]
  }
}
```

- `/myPath` GET becomes two routes, `/my-path` and `/my-path2`, each with its tags.
- `/myPath` DELETE becomes `/my-path2` only.
- `/myPath/customers` GET becomes `/my-path2/customers` (the entry without `verbsToTransform` matches sub-paths; the
  one with it matches the exact path only).
- `/yourPath` is untouched.
- This is also how you set custom tags; there is no separate per-service `tags` key.

## baseSwagger

The first-level fields of the merged document (any field of OpenAPI 2.0 or 3.0). If you set it, include everything
needed: it replaces the default. Typical:

```json
"baseSwagger": {
  "swagger": "2.0",
  "consumes": ["application/json"],
  "produces": ["application/json"],
  "info": { "termsOfService": "https://example.com/tos", "license": { "name": "MIT", "url": "https://opensource.org/license/mit" } },
  "securityDefinitions": {
    "APISecretHeader": { "type": "apiKey", "in": "header", "name": "secret" }
  },
  "security": [ { "APISecretHeader": [] } ]
}
```

Bearer token example from the docs: `securityDefinitions.BearerToken = {"type": "http", "scheme": "bearer",
"bearerFormat": "JWT"}` with `security: [{"BearerToken": []}]`. OAuth 2.0: an `oidc` entry with `type: "oauth2"`,
`flow: "accessCode"`, `authorizationUrl`, `tokenUrl`, `scopes`. Global servers for the API Portal: `baseSwagger.servers`
(see the FAQ).

## subswaggers

Filtered views of the merged document, each served at `/openapi/v3/<key>` (and `/swagger/…`, `/openapi/v3-1/…`), listed
by `/…/subswaggers/`.

```json
"subswaggers": {
  "/project-name-cool-tag.json": {
    "name": "My Cool Project - Tags filter",
    "tagName": "My Cool Project 1",
    "expression": "'cool-project' in tags"
  },
  "/project-name-no-get-routes.json": {
    "name": "My Cool Project 3 - Method filter",
    "tagName": "My Cool Project 3",
    "expression": "'GET' !== method"
  }
}
```

`expression` is evaluated as simple JavaScript with the variables `method`, `path`, `tags`; routes where it is false are
left out. `name` is the label in the UI; `tagName` groups the matching routes. (Console-only keys
`servicesUrlsBefore` / `servicesUrlsAfter` are NOT valid in the file.)

## apiPortalConfig (3.9.0+)

```json
"apiPortalConfig": {
  "apiPrefix": "/custom-prefix",
  "logoUrl": "/your-logo-url",
  "faviconUrl": "/your-favicon-url",
  "oauthConfig": { "clientId": "my-client-id", "usePkceWithAuthorizationCodeGrant": true, "scopes": ["openid"] }
}
```

`oauthConfig` takes the swagger-ui OAuth 2.0 options. The configuration page puts it inside `apiPortalConfig`; one FAQ
puts `oauthConfig` at the first level. Prefer the configuration page; check
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/configuration if it does not apply.
Note `clientId` is not a secret; never put a client secret here.

## Environment variables

| Name | Default | Meaning |
|---|---|---|
| `CONFIG_FILE_PATH` | none (required) | path of the configuration file; Marketplace default `/home/node/app/configs/config.json` |
| `HTTP_PORT` | Marketplace sets `3000` | listening port (lc39) |
| `LOG_LEVEL` | | lc39 log level |
| `TRUSTED_PROXIES` | | list of trusted proxy IPs |
| `MERGE_STRATEGY` | `THROWS` | `THROWS` or `FIRST` |
| `TIMEOUT_CHECKUP_PROBE_DEPENDENCIES_IN_SECOND` | `10` | timeout of the dependency check |
| `CONCURRENT_REQUEST_LIMIT` | `10` | concurrent downloads of service documents |
| `PREVENT_REQUEST_BODY_CONFLICTS` | `false` | disables `requestBodies` aggregation when converting Swagger 2 to OpenAPI 3 (same as `resolveInternal` of swagger2openapi) |

## Endpoints

| Route | Returns |
|---|---|
| `/swagger/json`, `/swagger/yaml` | merged doc, Swagger 2.0 (OpenAPI 3.x inputs are left out) |
| `/openapi/v3/json`, `/openapi/v3/yaml` | merged doc, OpenAPI 3.0 |
| `/openapi/v3-1/json`, `/openapi/v3-1/yaml` | merged doc, OpenAPI 3.1 |
| query `subswaggersInDescription` | default `true`: sub-swagger links in the description |
| `/swagger/subswaggers/`, `/openapi/v3/subswaggers/`, `/openapi/v3-1/subswaggers/` | sub-swagger list; query `includeAll` (default `true`) adds "ALL" |
| `/openapi/v3/<name>.json` | one sub-swagger |
| `/swagger/` | API Portal static UI |
| `/ui-config`, `/api-portal/config` | API Portal config |
| `/-/healthz`, `/-/ready`, `/-/check-up` | probes; check-up tests the dependencies |

Mia-Platform Console exposes it through the gateway as: `/documentations/api-portal` → rewrite `/swagger` (portal UI;
unset "Support only JSON format" on request and response), `/api/openapi` → `/openapi/v3-1` (or `/openapi/v3`,
`/openapi/v2` per the application docs; the APIs page names the Swagger 2 route `/swagger/json`, check which your version answers), `/api/openapi/raw` → `/`. Older docs list `/documentations/openapi` → `/openapi`.

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/configuration ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/apis ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/swagger-aggregator/changelog ,
https://docs.mia-platform.eu/docs_files_to_download/swagger-aggregator/swagger-aggregator-config.jsonschema.js ,
https://docs.mia-platform.eu/docs/products/console/api-console/advanced-section/swagger-aggregator/configuration ,
https://docs.mia-platform.eu/docs/runtime-components/applications/api-documentation-aggregator/faqs
