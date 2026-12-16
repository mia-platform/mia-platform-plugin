# CRUD Service environment variables (v7)

The service validates its environment against `envSchema.js` at start. Required: `MONGODB_URL`,
`COLLECTION_DEFINITION_FOLDER`, `USER_ID_HEADER_KEY`. A missing one stops the start with a validation error.

## Service variables

| Name | Type | Default | Meaning |
|---|---|---|---|
| `MONGODB_URL` | string | (required) | MongoDB connection string. Must include the database name. Treat it as a secret when it has a password. |
| `COLLECTION_DEFINITION_FOLDER` | string | (required; docs give `/home/node/app/collections`) | Absolute path of the folder with one `*.json` / `*.js` file per collection. |
| `VIEWS_DEFINITION_FOLDER` | string | unset = no views (docs give `/home/node/app/collections`) | Absolute path of the folder with one file per view. Use a folder different from the collections one. If set, it must exist. |
| `USER_ID_HEADER_KEY` | string | (required) | Header that carries the user id (matched lowercase). Fills `creatorId` / `updaterId`. README example: `userid`. |
| `CRUD_MAX_LIMIT` | number | 200 | Most documents one query returns (`_l` above it is refused). |
| `CRUD_LIMIT_CONSTRAINT_ENABLED` | boolean | true | When false, `CRUD_MAX_LIMIT` is ignored. |
| `MONGODB_MAX_IDLE_TIME_MS` | number | 0 | MongoDB `maxIdleTimeMS`; 0 keeps connections open. |
| `ENABLE_STRICT_OUTPUT_VALIDATION` | boolean | false | Answers must match the schema; non-compliant stored documents make GETs fail. |
| `MAX_MULTIPART_FILE_BYTES` | number | 100 | Max size, in MB, of a multipart request (import). |
| `TRUSTED_PROXIES` | string | `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` | Trusted proxies. |
| `OPEN_API_SPECIFICATION` | `swagger` \| `openapi` | `swagger` | Spec version served at `/documentation`. |
| `ALLOW_DISK_USE_IN_QUERIES` | boolean | unset | Sets `allowDiskUse`. Needs MongoDB 4.4+, else all GETs fail. |
| `HELPERS_PREFIX` | string | `/-/` | Prefix of helper routes such as `/-/schemas`. |
| `DISABLE_INDEX_MANAGEMENT` | boolean | false | When true the service does not create or drop indexes. |
| `FASTIFY_PLUGIN_TIMEOUT_MS` | number | 20000 | Time allowed to load a plugin at start (added in 7.2.5); raise it with many collections or a slow database. |

Set by the image (Dockerfile), override only if needed: `HTTP_PORT=3000`, `LOG_LEVEL=info` (`trace`, `debug`, `info`,
`warn`, `error`, `fatal`), `SERVICE_PREFIX=/`, `EXPOSE_METRICS=true`, `ENABLE_TRACING=false`,
`CRYPT_SHARED_LIB_PATH=/cryptd/mongo_crypt_v1.so`. Health check: `GET /-/healthz`.

## Encryption variables (MongoDB CSFLE, Atlas / Enterprise only)

`KMS_PROVIDER` (`none` default, `local`, `gcp`). With `local`: `LOCAL_MASTER_KEY_PATH`, `KEY_VAULT_NAMESPACE`
(`database.collection`), `CRYPT_SHARED_LIB_PATH`. With `gcp`: `KMS_GCP_EMAIL`, `KMS_GCP_PROJECT_ID`, `KMS_GCP_LOCATION`,
`KMS_GCP_KEY_RING`, `KMS_GCP_KEY_NAME`, `KMS_GCP_PRIVATE_KEY_PATH`, `KEY_VAULT_NAMESPACE`, `CRYPT_SHARED_LIB_PATH`.
The key files are file secrets (`vfs_env_set(action: set_file)`). Details: check
https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/encryption_configuration

## Names v7 does not read

The schema has no `USERID_HEADER_KEY` (without the underscore), `CLIENTTYPE_HEADER_KEY`, `BACKOFFICE_HEADER_KEY`,
`USER_ID_DEFAULT`, `USER_PROPERTIES_HEADER_KEY`, `GROUPS_HEADER_KEY`. Those belong to services built on Mia-Platform's
custom-plugin-lib, and a Console may add them to every service. Setting them does nothing here; the CRUD Service's
user header is `USER_ID_HEADER_KEY`. Unknown variables are not an error.

## Console Next delivery and these names

Console Next does not copy a variable whose name contains PASSWORD, PASSWD, SECRET, TOKEN, KEY, CREDENTIAL, PRIVATE or
AUTH, unless the name ends in what only points at one (`_HEADER_KEY`, `_PATH`, `_NAME`, `_URL`, `_ID`, …).
So `USER_ID_HEADER_KEY`, `LOCAL_MASTER_KEY_PATH`, `KMS_GCP_KEY_NAME`, `KMS_GCP_PRIVATE_KEY_PATH` are carried, `KEY_VAULT_NAMESPACE` and `KMS_GCP_KEY_RING` are dropped (set them in Console Next). An older Console Next also
drops `USER_ID_HEADER_KEY` (required: set it there).
In a compose **stack** (two or more images: the usual case, see SKILL.md section 6) `${…}` is interpolated from the folder's
`.env` and Mia-Platform's variables of the service (not its secrets), and a data store's password repeated in `MONGODB_URL` is
read from the generated credentials Secret. A compose file with a single image still drops values written as `${…}`.

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/configuration ,
https://github.com/mia-platform/crud-service/blob/main/envSchema.js ,
https://github.com/mia-platform/crud-service/blob/main/Dockerfile ,
https://github.com/mia-platform/crud-service/blob/main/CHANGELOG.md
