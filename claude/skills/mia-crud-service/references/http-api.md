# CRUD Service HTTP API

`{base}` is the service URL (the preview link, or `http://crud-service:3000` inside the compose stack); `{ep}` is the
collection's `endpointBasePath`. The live list is the Swagger UI at `{base}/documentation/`.

## Routes

Collections and views:

| Method | Route | Does |
|---|---|---|
| GET | `{ep}/` | List documents (`PUBLIC` only by default; at most 200 unless `_l`, capped by `CRUD_MAX_LIMIT`). |
| GET | `{ep}/{id}` | One document. 404 if missing or not in the requested state. |
| GET | `{ep}/count` | Integer. Counts `PUBLIC` by default. |
| GET | `{ep}/export` | Stream: `Accept` `application/x-ndjson` (default), `application/json`, `text/csv`, `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` (xlsx), `application/vnd.ms-excel` (xls). |

Collections only (and writable views, see collections.md):

| Method | Route | Does |
|---|---|---|
| POST | `{ep}/` | Insert one. Answers `{"_id": "…"}`. |
| POST | `{ep}/upsert-one` | Find by query params, then update with `$set` / `$unset` / … or insert (`$setOnInsert` only on insert). Not atomic. |
| POST | `{ep}/bulk` | Insert an array. Answers an array of `{"_id"}`. |
| POST | `{ep}/validate` | Check a body without inserting. |
| POST | `{ep}/{id}/state` | Body `{"stateTo": "PUBLIC"}`. |
| POST | `{ep}/state` | Many: body `[{"filter": {…}, "stateTo": "TRASH"}, …]`. Answers the number changed. |
| POST | `{ep}/import` | Multipart file (`json`, `ndjson`, `csv`): insert; fails on an existing `_id`. 201. |
| PATCH | `{ep}/{id}` | Update one with operators. |
| PATCH | `{ep}/` | Update every match of the query params. Answers the count. |
| PATCH | `{ep}/bulk` | Body `[{"filter": {…}, "update": {"$set": {…}}}, …]`. |
| PATCH | `{ep}/import` | Multipart file: upsert by `_id` (or by the whole document when it has no `_id`). |
| DELETE | `{ep}/{id}` | Hard delete one. 204, or 404. |
| DELETE | `{ep}/` | Hard delete every match. 200 with the count (0 when none). |

Helpers: `GET /-/schemas` (all collection schemas), `GET {ep}/schema` (one), `GET /-/healthz`, `GET /-/ready`. Joins:
`GET /join/<one-to-one|one-to-many|many-to-many>/<from ep>/<to ep>/export` (ndjson).

## Query parameters

| Param | Meaning |
|---|---|
| `_q` | MongoDB filter as URL-encoded JSON. Operators: `$gt`, `$lt`, `$gte`, `$lte`, `$eq`, `$ne`, `$in`, `$nin`, `$all`, `$exists`, `$nearSphere`, `$regex`, `$elemMatch`, `$options`, `$text`. |
| `<field>=<value>` | Equality filter on a schema field, e.g. `?author=Frank%20Herbert`. |
| `_p` | Projection, comma-separated: `_p=title,price`. |
| `_rawp` | Raw MongoDB projection JSON (aggregation operators allowed). Not together with `_p`. |
| `_s` | Sort; `-` prefix for descending; repeat or comma-separate: `_s=-price,title`. |
| `_l` | Limit. |
| `_sk` | Skip (pagination: `_sk=20&_l=10`). |
| `_st` | States, comma-separated: `_st=PUBLIC,DRAFT`. |
| `_useEstimate` | On `/count`: `true` uses collection metadata, ignores filters, counts all states. |
| `_exportOpts` | On `/export`: `{"delimiter": ";"}` for CSV. |

Fields not in the schema are refused with 400 (v7) and stripped from answers.

## Update operators (PATCH, upsert-one)

`$set`, `$unset`, `$inc`, `$mul`, `$currentDate`, `$push`, `$pull`, `$addToSet`, `$setOnInsert` (upsert only). Arrays:
`"field.$.replace"` and `"field.$.merge"` patch the first element matched by the filter. `__STATE__` cannot change with
PATCH; use `/state`.

## Headers

| Header | Meaning |
|---|---|
| value of `USER_ID_HEADER_KEY` (e.g. `userid`) | Who makes the change; written in `creatorId` / `updaterId`. |
| `acl_rows` | Stringified JSON array of MongoDB filters, ANDed with the query: `[{"price":{"$gt":10}}]`. |
| `acl_read_columns` | Stringified JSON array of the only properties to return: `["title","price"]`. |
| `json-query-params-encoding` | `base64`: `_q` (and other JSON params) are base64 instead of URL-encoded. |

The CRUD Service does no authentication itself: in Mia-Platform a gateway / authorization service sets these headers.
Do not expose it to the internet unprotected; let the app's own server call it.

## `__STATE__` transitions

| From \ To | PUBLIC | DRAFT | TRASH | DELETED |
|---|---|---|---|---|
| PUBLIC | - | ok | ok | - |
| DRAFT | ok | - | ok | - |
| TRASH | - | ok | - | ok |
| DELETED | - | - | ok | - |

Other transitions answer 400. Setting the current state again succeeds and updates `updaterId` / `updatedAt`.
`TRASH` / `DELETED` are soft delete; `DELETE` routes delete for real.

## Examples

```sh
B=http://crud-service:3000
# insert, bulk insert
curl -X POST "$B/books/" -H 'content-type: application/json' -H 'userid: ada' -d '{"title":"Dune","price":14.99}'
curl -X POST "$B/books/bulk" -H 'content-type: application/json' -d '[{"title":"Emma","price":8},{"title":"Ulysses","price":12}]'
# read: page 2 of 10, newest first, two fields, PUBLIC and DRAFT
curl "$B/books/?_st=PUBLIC,DRAFT&_s=-createdAt&_sk=10&_l=10&_p=title,price"
# filter {"price":{"$gte":10},"title":{"$regex":"^D","$options":"i"}}
curl -G "$B/books/" --data-urlencode '_q={"price":{"$gte":10},"title":{"$regex":"^D","$options":"i"}}'
# text search (needs a text index) and near (needs a geo index)
curl -G "$B/books/" --data-urlencode '_q={"$text":{"$search":"dune"}}'
curl -G "$B/shops/" --data-urlencode '_q={"position":{"$nearSphere":{"from":[9.18,45.43],"minDistance":0,"maxDistance":1200}}}'
curl "$B/books/count"
curl "$B/books/export" -H 'accept: text/csv' -G --data-urlencode '_exportOpts={"delimiter":";"}'
# update one, update many, bulk update, upsert
curl -X PATCH "$B/books/<id>" -H 'content-type: application/json' -d '{"$set":{"price":9.99},"$inc":{"stock":1}}'
curl -X PATCH "$B/books/?author=Frank%20Herbert&_st=PUBLIC" -H 'content-type: application/json' -d '{"$set":{"discount":true}}'
curl -X PATCH "$B/books/bulk" -H 'content-type: application/json' -d '[{"filter":{"_id":"<id>"},"update":{"$set":{"discount":true}}}]'
curl -X POST "$B/books/upsert-one?title=Dune" -H 'content-type: application/json' -d '{"$set":{"price":13},"$setOnInsert":{"stock":0}}'
# state: one, many
curl -X POST "$B/books/<id>/state" -H 'content-type: application/json' -d '{"stateTo":"PUBLIC"}'
curl -X POST "$B/books/state" -H 'content-type: application/json' -d '[{"filter":{"title":"Emma"},"stateTo":"TRASH"}]'
# import a file, delete
curl -X POST "$B/books/import" -F 'file=@books.csv'
curl -X DELETE "$B/books/<id>"
curl -X DELETE "$B/books/?_st=TRASH"
```

## Response codes

200, 201 (insert, import), 204 (delete one), 304; 400 (bad query, unknown field, forbidden state change), 401, 403,
404, 409 (unique index violation; v6 used 422), 410, 415 (unsupported import type); 500, 503.

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/overview_and_usage ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/guides/migration-guide-v7 ,
https://github.com/mia-platform/crud-service/blob/main/README.md ,
https://github.com/mia-platform/crud-service/blob/main/docs/10_Overview_and_Usage.md ,
https://github.com/mia-platform/crud-service/blob/main/lib/JSONSchemaGenerator.js
