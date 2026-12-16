# CRUD Service collection and view definitions

One file per collection in `COLLECTION_DEFINITION_FOLDER`, one per view in `VIEWS_DEFINITION_FOLDER`. Files must end in
`.json` or `.js` (a `.js` file does `module.exports = { … }`); other files are ignored. A file that breaks the model
schema stops the start with `invalid collection definition: <ajv errors>`.

## Collection keys

| Key | Required | Meaning |
|---|---|---|
| `name` | yes | MongoDB collection name; also identifies the model. |
| `endpointBasePath` | yes | Route prefix, e.g. `/books`. |
| `schema` | yes (or `fields`) | JSON Schema of the document (current format). |
| `fields` | yes (or `schema`) | Older array format, documented as deprecated; still accepted. |
| `indexes` | yes | Index list (may hold only the `_id` index). |
| `defaultState` | no | State of a new document: `PUBLIC`, `DRAFT` (default), `TRASH`, `DELETED`. |
| `defaultSorting` | no | e.g. `{ "createdAt": -1 }`; used only when the request has no `_s`. Cover it with an index. |
| `tags` | no | Swagger groups for the routes. |
| `id`, `description` | no | Labels. |

## Fields in the `schema` format

`schema` is `{ "type": "object", "required": [...], "properties": { ... } }`. List the default fields in
`properties` (and in `required`), as every official example does:

```json
"_id":       { "type": "string", "pattern": "^[a-fA-F0-9]{24}$", "__mia_configuration": { "type": "ObjectId" } },
"creatorId": { "type": "string" },
"createdAt": { "type": "string", "format": "date-time" },
"updaterId": { "type": "string" },
"updatedAt": { "type": "string", "format": "date-time" },
"__STATE__": { "type": "string", "enum": ["PUBLIC", "DRAFT", "TRASH", "DELETED"] }
```

`_id` as a plain `{ "type": "string" }` (no `__mia_configuration`) makes string ids (UUID v4) instead of ObjectId.

Property keys allowed: `type` (`string`, `number`, `integer`, `boolean`, `object`, `array`, `null`), `nullable`,
`format` (`date-time`, `date`, `time`, `duration`), `pattern`, `enum`, `description`, `properties`, `items`,
`required`, `additionalProperties`, and `__mia_configuration` with `type: "ObjectId"` or `type: "GeoPoint"` and
`encryption: { enabled, searchable }`.

| Doc type | In `schema` |
|---|---|
| String | `{ "type": "string" }` |
| Number | `{ "type": "number" }` |
| Boolean | `{ "type": "boolean" }` |
| Date | `{ "type": "string", "format": "date-time" }` |
| ObjectId | `{ "type": "string", "__mia_configuration": { "type": "ObjectId" } }` |
| GeoPoint | `{ "type": "object", "__mia_configuration": { "type": "GeoPoint" } }`; value `[longitude, latitude]`, e.g. `{"position": [9.232457, 45.443919]}` |
| Object | `{ "type": "object", "properties": { … }, "additionalProperties": false }` (give it a schema) |
| Array of strings / numbers / objects / ObjectIds | `{ "type": "array", "items": { … } }` |

Required = listed in the object's `required` array. Nullable = `"nullable": true` on the property.

## Fields in the older `fields` format

```json
"fields": [
  { "name": "_id", "type": "ObjectId", "required": true },
  { "name": "creatorId", "type": "string", "required": true },
  { "name": "createdAt", "type": "Date", "required": true },
  { "name": "updaterId", "type": "string", "required": true },
  { "name": "updatedAt", "type": "Date", "required": true },
  { "name": "__STATE__", "type": "string", "required": true },
  { "name": "title", "type": "string", "required": true, "nullable": false },
  { "name": "tags", "type": "Array", "items": { "type": "string" } }
]
```

`type`: `ObjectId`, `string`, `number`, `boolean`, `Date`, `GeoPoint`, `RawObject`, or `Array` with `items.type` in
`string`, `number`, `RawObject`, `ObjectId`. The six default fields are mandatory with `required: true`. A `RawObject`
can carry a `schema`. Prefer the `schema` format for new files.

## Indexes

Every index needs `name`, `type`, `unique`. Optional on all: `usePartialFilter`, `partialFilterExpression` (a string).
Nested fields use dot notation (`"address.city"`).

```json
"indexes": [
  { "name": "_id", "type": "normal", "unique": true, "fields": [{ "name": "_id", "order": 1 }] },
  { "name": "authorTitle", "type": "normal", "unique": false,
    "fields": [{ "name": "author", "order": 1 }, { "name": "title", "order": -1 }] },
  { "name": "isbnUnique", "type": "normal", "unique": true, "fields": [{ "name": "isbn", "order": 1 }] },
  { "name": "expireSessions", "type": "normal", "unique": false, "expireAfterSeconds": 3600,
    "fields": [{ "name": "createdAt", "order": 1 }] },
  { "name": "positionIndex", "type": "geo", "unique": false, "field": "position" },
  { "name": "tenantHash", "type": "hash", "unique": false, "field": "tenantId" },
  { "name": "textIndex", "type": "text", "unique": false,
    "fields": [{ "name": "title" }, { "name": "author" }], "weights": { "title": 10, "author": 2 },
    "defaultLanguage": "english" }
]
```

- **normal**: one or more `fields` with `order` 1 / -1. Can be unique.
- **TTL**: a `normal` index with `expireAfterSeconds` and exactly one field (a Date). Can be unique.
- **geo**: `field` (one GeoPoint); 2D sphere queries with `$nearSphere`. Can be unique.
- **hash**: `field` (one); `unique` must be `false`.
- **text**: at most one per collection; `fields` (names only), optional `weights`, `defaultLanguage`,
  `languageOverride`. Strings and arrays of strings only. Not usable with encryption.
- A unique index fails the start if existing documents share a value, or lack the field (all count as `null`).
- Indexes on the collection that are not listed are **dropped** at start, unless their name starts with `preserve_`.
  `DISABLE_INDEX_MANAGEMENT=true` turns index handling off.

## Views

A view needs two files with the same `name`:

1. In `VIEWS_DEFINITION_FOLDER`: `name`, `source` (source collection), `type: "view"`, `pipeline` (MongoDB aggregation
   stages), optional `enableLookup` (default false).
2. In `COLLECTION_DEFINITION_FOLDER`: a collection file with that `name`, its `endpointBasePath` and the `schema` (or
   `fields`) of the view's output records.

```json
{ "name": "books-cheap", "source": "books", "type": "view",
  "pipeline": [
    { "$match": { "price": { "$lt": 10 } } },
    { "$project": { "_id": 1, "title": 1, "price": 1, "creatorId": 1, "createdAt": 1,
                    "updaterId": 1, "updatedAt": 1, "__STATE__": 1 } }
  ] }
```

The pipeline must keep `__STATE__` in every output record, or the record is always filtered out. A plain view gets the
read routes only: `GET /`, `GET /:id`, `GET /count`, `GET /export`.

## Writable views (`enableLookup: true`)

Needs MongoDB above 4.4. Adds `POST` (insert into the source collection), `PATCH` (change lookup references) and `DELETE`
(remove from the source, no cascade) to the view routes, plus `GET <view endpoint>/lookup/<field>` for each first-level
`$lookup`, listing the values that field can take. Rules:

- at least one `$lookup`; one-to-one or one-to-many, one level deep only;
- each `$lookup` pipeline returns an object with `value` = the referenced `ObjectId` (the foreign key), plus extra
  fields such as `label`;
- extra computed fields must be cast with `$toBool`, `$toDate`, `$toDecimal`, `$toDouble`, `$toInt`, `$toLong`,
  `$toObjectId`, `$toString`;
- `POST` works only when the view schema matches the source schema in all fields except the lookup ones.

```json
{ "name": "orders-details", "source": "orders", "type": "view", "enableLookup": true,
  "pipeline": [
    { "$lookup": { "from": "riders", "localField": "riderId", "foreignField": "_id", "as": "rider",
        "pipeline": [
          { "$match": { "__STATE__": "PUBLIC" } },
          { "$project": { "_id": 0, "value": { "$toObjectId": "$_id" },
                          "label": { "$toString": { "$concat": ["$firstName", " ", "$lastName"] } } } } ] } },
    { "$unwind": { "path": "$rider", "preserveNullAndEmptyArrays": true } },
    { "$project": { "riderId": 0 } }
  ] }
```

Its collection file declares `rider` as an object (`RawObject`) whose `value` is an ObjectId and `label` a string. Full
worked example (one-to-one and one-to-many): check
https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/writable_views

Source: https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/overview_and_usage ,
https://docs.mia-platform.eu/docs/runtime-components/plugins/crud-service/writable_views ,
https://github.com/mia-platform/crud-service/blob/main/README.md ,
https://github.com/mia-platform/crud-service/blob/main/lib/model.jsonschema.js ,
https://github.com/mia-platform/crud-service/tree/main/tests/newCollectionDefinitions ,
https://github.com/mia-platform/crud-service/tree/main/tests/viewsDefinitions
