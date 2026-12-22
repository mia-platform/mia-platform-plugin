---
name: new-app
description: Build a new app in your Mia-Platform sandbox and return its preview link
argument-hint: <what to build>
disable-model-invocation: true
---

Build this in my Mia-Platform sandbox: $ARGUMENTS

Follow the Mia-Platform sandbox rules. First search the Portal for apps and pieces to reuse
(`vfs_portal_info` view `discover`, when listed) and propose them; go on from scratch only if nothing fits or the person says so. Create a project with a specific name and the right `stack` (`sandbox_create_project`); before writing code, add the
requirement(s) for what was asked (`vfs_requirement (action: add)`, with acceptance criteria) and claim the one you build
(`action: claim`); replace
the starter's placeholder with the real feature, add a backend service only if the request needs one. Keep the starter's
tests and write at least one test for each requirement you build, in the service's own test setup (publishing is blocked
without tests that run and a coverage report); add a dependency only after checking it (`vfs_quality (view: package)`). Then get the preview
link, make sure `vfs_preview_status` is healthy and run the visual check for a UI. A service with no starter stack (a
Makefile, a script, a Dockerfile) gets its start from `vfs_how_it_runs`; a Docker Compose app is its own service
(`services/stack/compose.yaml`), and a compose file inside a service is pinned and started with `vfs_runnables` (with
`set_entry` for the compose service the preview should open, and `set_default_app` when it is the app people open). Finish with the preview link(s)
(the `share_url` when there is one) a short summary of the files you wrote, and
the requirement ids (moved to `done` when their criteria hold, else released with what is left).
