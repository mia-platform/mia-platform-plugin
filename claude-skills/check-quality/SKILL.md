---
name: check-quality
description: Run the quality checks of your Flow sandbox app (tests, lint, secrets, vulnerabilities, licences) and fix what blocks publishing
argument-hint: "[project id] [checks or what to look at]"
disable-model-invocation: true
---

Check the quality of my Flow sandbox app before I publish it. $ARGUMENTS

Follow the Mia-Platform Flow sandbox rules. Open the project (its tools then act on it; pass `project_id` or `project_ref` if the session has opened several). Start the checks with
`vfs_quality_run` (`before_publish=true`, or the `checks` I named, with a one-line `summary`, and `start_services=true` so
stopped services get started for their tests and stopped after), follow it with `vfs_quality (view: status)` and
`wait_seconds=90` until `done` is true (never sleep in `vfs_bash` to wait), then read what blocks with `vfs_quality (view: results)` (`blocking_only=true` first). Fix the causes in the
code with `vfs_edit` (with a `summary`) and run the checks again until the gate passes. A missing check (no tests, no
coverage report, tests Flow cannot run, no linter or lockfile: `missing` in the status) is a gap, never a pass: close it by
adding what is missing; only I can waive it, with a reason, in Flow's Quality settings. Never ignore a finding on your own:
if one should be ignored, tell me why and only after I agree add it with `vfs_quality_settings` (set `quality-settings`; `add_ignore`, my reason
and an end date). Do not try to publish past the gate: if something still blocks, tell me what, and that the project owner
can override it in Flow's Quality tab with a written reason. Finish with the gate's state, what you fixed, and the Quality
tab's `flow_url`.
