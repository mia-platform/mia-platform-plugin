---
name: debug-request
description: Find out why a request to your Mia-Platform sandbox app fails, from its traces, and fix it
argument-hint: "[project id] [route, correlationId or what you saw]"
disable-model-invocation: true
---

A request to my Mia-Platform sandbox app fails or is slow. $ARGUMENTS

Follow the Mia-Platform sandbox rules. Open the project (`sandbox_list_projects` / `sandbox_open_project` if it is not
open; its tools then act on it). Find the request with `vfs_traces` (`status="failed"`, or `q=` the route or
correlationId I gave), read it with `vfs_traces (view: get)`, and use its error in words, code location and log lines to find the
cause in the code (`vfs_read_file`, `vfs_grep`). If it never reached its service (`target` and `logs_around` in the
answer), start or fix that service first. If tracing is off, use `vfs_preview_status (view: logs)`; for an app run from a pinned
compose file, read each container's own lines with `vfs_runnables(action="logs", path, compose_service)` and their
states with `action="status"`. Fix it with `vfs_edit`
(with a `summary`), restart the service if needed, then reproduce the request with `vfs_api_send` (as the right kind of
user) until it succeeds. Tell me what was wrong, what you changed, and give me the `flow_url` of the request in the Traces
tab. If the fix needs a data change, preview it with `vfs_data_preview_write` and ask me before applying it.
