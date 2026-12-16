---
name: check-data
description: Look at the data in your Mia-Platform sandbox app (tables, documents, keys, files, topics) and fix it safely
argument-hint: "[project id] [what to look at or fix]"
disable-model-invocation: true
---

Check the data of my Mia-Platform sandbox app. $ARGUMENTS

Follow the Mia-Platform sandbox rules. Open the project (its tools then act on it; pass `project_id` or `project_ref` if the session has opened several), start with
`vfs_data`, then read what matters with `vfs_data (what: table)`, `vfs_data_query` (read only), `vfs_data (what: redis)`,
`vfs_data (what: s3)` or `vfs_data (what: kafka)`, and `vfs_data_query (mode: explain)` for a slow query. Tell me what you found, plainly, with the Data
tab's `flow_url`. Change nothing on your own: if something should change, call `vfs_data_preview_write` (if it is not
listed, first `sandbox_toolsets(action: "enable", toolsets: ["data-changes"])`), show me what it
would change (and whether it can be undone), and only after I agree apply it with `vfs_data_apply_write` and a one-line
`summary`. To delete, copy or move many files of a bucket, use one `s3_delete` / `s3_copy` / `s3_move` with `keys` or
`prefix` (not one call per file) and show me the preview's count and size first. Give me the `change_id` so it can be undone with `vfs_data_apply_write (action: undo)` within 10 minutes.
Stores that run in Docker (compose files, image or Dockerfile services) are listed by `vfs_data` under
`docker` with an id `d-…`: pass `docker: "d-…"` to the same tools to read or change them. Never start a stopped app
yourself to look at its data; tell me and let me start it.
