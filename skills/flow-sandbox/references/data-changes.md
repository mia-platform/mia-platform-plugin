# Changing data and restore points

Part of the Mia-Platform Flow rules, read when the task needs it.

## Inspect data freely, change it only with preview and summary

- Reads are free: `vfs_data` (every store, its tables, collections, keys, buckets, topics), `vfs_data (what: table)`
  (rows and documents, paged), `vfs_data_query` (always read only), `vfs_data (what: redis)`, `vfs_data (what: s3)`, `vfs_data (what: kafka)`,
  `vfs_data_query (mode: explain)` for a slow query.
- Changing rows needs the `data-changes` set: if `vfs_data_preview_write` is not listed,
  `sandbox_toolsets(action: "enable", toolsets: ["data-changes"])` first (it also brings `vfs_data_apply_write` and
  `vfs_data_restore`).
- **Never change data without a preview and the person's agreement.** Every change is two steps:
  `vfs_data_preview_write(action=…)` shows what would change without changing anything (statements, cascades, the current
  value) and returns a `preview_id`; show that to the person, and only once they agree call
  `vfs_data_apply_write(preview_id, summary)`. The `summary` (one line in their language, e.g. "Cancelled the 3 test
  orders") is what the project's Activity shows. Keep the `change_id` it returns: `vfs_data_apply_write (action: undo)(change_id)` puts the data
  back for 10 minutes. Kafka, `query_write` and S3 uploads cannot be undone: say so before applying.
- Many S3 objects at once: one `s3_delete` with `keys` or `prefix`, `s3_copy` / `s3_move` with `keys` or `prefix` into
  folder `to` (`to_bucket` for another bucket); up to 10,000 objects. Show the preview's count and size; when it says
  NOT undoable (over 500 MB to keep aside), tell the person before applying.
- Prefer row-level actions (`table_changes`, `mongo_replace`, `redis_set`, …) to `query_write`; import a CSV with
  `import_csv`, a JSON array with `import_json`.
- Seed data and schemas belong in the code (`vfs_scaffold (what: db)`, `db/init/`), not in one-off writes.

## Restore points: the way back for data

- The project's data has restore points (hourly, saved by the person, taken automatically before a destructive change
  or an applied migration, and the admin's nightly backup): `vfs_data (what: restore_points)` lists them with what each holds.
- Before a risky data change or a migration you run another way (a script in `vfs_bash`), save one with
  `vfs_data_restore (action: save)(name)`, and tell the person its name.
- **Never restore without the person's explicit go-ahead.** `vfs_data_restore` replaces the current data of the chosen
  stores and restarts the services. First show them the point (when, what it holds) and which stores would be replaced,
  ask, and only after they say yes call it with `confirm` set to the project's name as they confirmed it and a `summary`.
  Never pick a point on your own to "fix" data. A restore saves a "Before restoring" point first: tell them it can be
  undone with that one. Every store is in restore points (PostgreSQL, MySQL, MongoDB, Redis, SQLite, S3, Neo4j, Kafka);
  Neo4j cannot be brought back from the admin's nightly backup.
