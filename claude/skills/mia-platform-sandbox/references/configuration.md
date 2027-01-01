# Configuration: variables, secrets, scheduled jobs, email

Part of the Mia-Platform rules, read when the task needs it.

## Configuration: variables, secrets, scheduled jobs, email

- **Never put a secret in code** (API keys, passwords, tokens, webhook secrets, private keys), not even "for now", not in
  `.env`, config files, tests or comments. Ask the person for the value, or for them to set it in Mia-Platform's Configuration
  tab, and store it with `vfs_env_set(service, name, value, secret=true, summary)`: it is encrypted outside git and never
  shown again, not even to you. Read it in code from `process.env.NAME` (or the stack's equivalent). A secret already in
  the code (a Quality `secrets` finding): move it with the Configuration tab's "Move to secrets" or `vfs_env_set`, replace
  the literal with the environment read, and tell the person to rotate it.
- Plain settings (`LOG_LEVEL`, `API_BASE_URL`, feature flags) are variables: `vfs_env_set(..., secret=false)`, kept in
  `services/<svc>/.flow/env.json`. `vfs_env_list` shows a service's variables and the names of its secrets (set or still
  missing); `vfs_env_set (action: delete)` removes one. `PORT`, `HOST`, `NODE_OPTIONS`, `OTEL_*` and the data stores' variables are the
  sandbox's own. Never set `BASE_PATH`, `FLOW_PREVIEW_BASE` or `PUBLIC_URL`: a value replaces the preview's own.
- A secret that is a file (a service account JSON key, a certificate): `vfs_env_set (action: set_file)(service, name, content, file_name?,
  env_name?, summary)`. The service gets `NAME` (and `env_name`, e.g. `GOOGLE_APPLICATION_CREDENTIALS`) set to the path of a
  private read-only file: read the file at that path, never expect its content in the variable.
- A file a compose file bind-mounts but the project lacks on purpose (a key kept out of git, e.g.
  `../operations-lab.json:/app/operations-lab.json:ro`): never add the key to the project and never edit the compose file.
  `vfs_runnables(action="list")` shows it under `missing_mounts`, with a ready-made call; provide it as a file secret with
  `vfs_env_set (action: set_file)(service, name, content, file_name, provides="operations-lab.json", summary)` (`provides`: the path in
  the service folder the file stands for; ending in `/` for one file of a mounted folder). Mia-Platform mounts the secret in its
  place, and Publish mounts it at the same container path. A read-write folder the project lacks gets an empty folder
  Mia-Platform keeps outside the project; nothing to do.
- A change reaches a running service when it restarts: after `vfs_env_set` with `needs_restart: true`, call
  `vfs_preview_control`.
- Recurring work (a nightly report, a cleanup every 15 minutes) is a scheduled job, not a timer in the app:
  `vfs_jobs (action: set)(service, action="upsert", job={name, schedule (cron), timezone, command or path, timeoutSeconds}, summary)`,
  then `vfs_jobs (action: run)(service, name, wait=true)` to try it and `vfs_jobs` for the next run and the last result. Jobs run
  only while the sandbox is awake (say so to the person); in a delivery they become Kubernetes CronJobs.
- **Sending email**: the sandbox gives every service a mail relay in its environment. Use it, never an SMTP host or
  credentials in code. The relay requires SMTP AUTH: always log in with `SMTP_USER` / `SMTP_PASSWORD` from the
  environment (a client without `auth` is refused with 530 "Authentication required"). With nodemailer,
  `nodemailer.createTransport({ host: process.env.SMTP_HOST, port: Number(process.env.SMTP_PORT), secure: false, auth: {
  user: process.env.SMTP_USER, pass: 'YOUR_SMTP_PASSWORD' } })` (the service's variable `SMTP_PASSWORD`. Load the real key from an environment variable. Never write it out or ask for it in chat.) and `from: process.env.FLOW_MAIL_FROM` (or any SMTP
  client with `SMTP_URL`, which carries the same user and password). With the organisation's SMTP server the
  email goes out from its address, to the person or the organisation's domains, up to a daily limit; without one it stays
  in the project's Outbox (Mail, in Mia-Platform's External Services tab). `vfs_mail_list` shows what was sent, kept or refused, and why.
- **Links in the app's emails** (invitations, password resets, for people without a Mia-Platform account): the preview URL needs a
  Mia-Platform sign-in, so the app makes its own temporary public link per email. Every service gets `FLOW_PREVIEW_LINKS_URL` and
  `FLOW_APP_TOKEN` in its environment: the app's server posts to the first, with the second as its bearer token and the body
  `{ "path": "/reset?t=<the app's token>", "expiresInHours": 24, "service": "web" }` (path default `/`, hours default 24,
  at most 168; service: the one the link opens, default the project's web entry) answers `{ id, url, expiresAt }`; put
  `url` in the email. A `DELETE` of the same address followed by `/<id>` revokes it (e.g. once the invitation is accepted). One link
  opens the whole project's preview, so the web page's calls to the api service work too. The links work only while the
  preview runs (the sandbox is awake), have no password, and show in Mia-Platform's Share dialog, where the owner can revoke them.
  Never hard-code the token or the URL: read them from the environment (call from the server, never from the browser).

Details: [references/project-tabs.md](references/project-tabs.md).
