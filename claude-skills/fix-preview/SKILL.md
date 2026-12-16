---
name: fix-preview
description: Diagnose and fix a broken preview in your Mia-Platform sandbox
argument-hint: "[project id] [what looks wrong]"
disable-model-invocation: true
---

My Mia-Platform sandbox preview is not working. $ARGUMENTS

Follow the Mia-Platform sandbox rules. Open the project (`sandbox_list_projects` / `sandbox_open_project` if it is not open), run
`vfs_preview_status` and read `vfs_preview_status (view: logs)` for each service, find the cause in the code, fix it with
`vfs_edit`, and repeat until the status is healthy. Do not retry an unchanged build. If the runner says "No supported
stack detected", or the service starts the wrong way, choose how it starts with `vfs_how_it_runs` (`list`, then `set` a
builder, a custom command or `stack=true`, with `restart=true`). For a compose file or Dockerfile inside a service use
`vfs_runnables`: fix its `problems` first (a mounted file the project lacks, in `missing_mounts`: ask me for it and
provide it with `vfs_env_set (action: set_file)` `provides`, never add it to the project), `pin` it, `start` it, read `status` and `logs` per `compose_service`, and
`set_entry` when the preview opens the wrong compose service. If every build keeps failing on stale files, offer
`sandbox_manage(action="clear_caches")` and run it only after I agree. Tell me what was wrong and give the working preview
link (the `share_url` when there is one).
