# Deliver a Fast Data v2 pipeline to Console Next

Publish → **Mia-Platform Console** (shown when Mia-Platform is connected to Console Next) sends the project (its
files and the app configuration: variables, secret names, jobs) to Console Next. Console Next registers a
Project (System), generates a Helm chart (`mia-app`) per Component, waits for the person's hand-off review,
then deploys to the dev Environment. Run the Quality checks first (`vfs_quality_run(before_publish=true)`).

## The stack is delivered whole

`services/fastdata/compose.yaml` (no Dockerfile, two or more published images, nothing built) is a **stack**:
Console Next makes **one Component per compose service**, named `<system>-<service>` (decision 29):

| In the compose file | Becomes | In this pipeline |
|---|---|---|
| A service with published `ports:` | `api` (HTTP on Service port 80, an API item, the gateway) | `gateway` |
| `expose:` only, or no port | `worker` (a Service on its ports when it has any) | `mongezium`, `sp-*`, `farm-data`, `kango`, `debezium`, `crud-service` |
| A data store or broker image (MongoDB, PostgreSQL, Kafka, Redpanda, …) | `datastore`: one replica, `Recreate`, a PersistentVolumeClaim (kept on uninstall), a Secret `<component>-credentials` generated at the first deploy | `redpanda`, `mongo`, `postgres` |
| A one-shot service (`restart: "no"` without ports, or what others wait for with `service_completed_successfully`) | `task`: a Job run as a Helm `post-install,post-upgrade` hook | `topics`, `mongo-init` |

What else it carries:

- **Order**: `depends_on`, each Component installed with `--wait`.
- **Commands and probes**: `entrypoint` → `command`, `command` → `args`; `healthcheck` (CMD and CMD-SHELL) →
  liveness, readiness a TCP probe on the first port; `mem_limit` → the memory limit.
- **Mounts**: bind mounts of files and folders anywhere in the project (`../fd-farm-data/config.json`,
  `./crud/collections`) → ConfigMap keys mounted with `subPath` (text only, 256 KiB a file, 512 KiB a folder,
  900 KiB a Component). The `fd-*` folders go with the stack, not on their own. Named volumes → claims;
  anonymous volumes and `tmpfs` → `emptyDir`.
- **Names**: in env values, command lines, healthchecks and mounted files, `service:port`, `scheme://service`,
  `@service` and host-like keys (`database.hostname=postgres`) or variables are rewritten to the Kubernetes
  Service names; ports keep their numbers. So `KAFKA_BROKERS=redpanda:9092`, `MONGODB_URL=mongodb://mongo:27017/…`,
  Redpanda's `--advertise-kafka-addr`, the replica-set host in the Mongo healthcheck, Debezium's
  `application.properties` and the cluster address in `envoy.yaml` all follow. The other Components of the
  project get the sibling variables (`<STACK>_<SERVICE>_URL`, `_HOST`, `_PORT`).
- **Passwords**: a data store's compose passwords (`POSTGRES_PASSWORD`, `user:pw@host` in a URL, a `password=`
  line of a mounted `.properties` file such as Debezium's) are read from its generated Secret.
- **Private images**: an image from a private registry (anything but Docker Hub, ghcr.io, quay.io, …) gets the
  pull Secret `registry-<host>`, written at every deploy from the **OCI registry Credential** of that host.

Every Component, mount, volume, Secret and rewrite is listed in Mia-Platform's Publish result and in the hand-off
review; anything left out is a warning there, never dropped silently.

## Before Publish

1. In Console Next, add an **OCI registry Credential for `nexus.mia-platform.eu`** (the Fast Data images
   `data-fabric/*` are private). Without it the deploy stops and says what to do.
2. Keep connection strings in the compose `environment` (as the stack does) and passwords as data-store
   passwords, not inside a JSON config file: a password in a JSON/YAML config file is only warned about.
3. Only the gateway publishes `ports:` (as in sandbox-run.md), so it is the one `api`; the rest are workers.

## After Publish

1. Console Next › the Project › Overview: "ready for your review". It lists each Component, its files,
   volumes, passwords, start order, every rewritten name, the private registries and their Credential, and
   what was left out.
2. Accept and deploy to dev; follow pods and logs on the Environment page. The `topics` and `mongo-init` Jobs
   run after install; a workload that cannot reach Kafka or MongoDB logs it and restarts.
3. Mia-Platform shows where the delivery stands after Publish (and on the project's Home).

## Remaining limits (decision 29 and the stack)

- The in-cluster Redpanda, MongoDB and Postgres are single-replica datastores: fine for dev; the review says
  production should use managed ones (then point `KAFKA_BROKERS` / `MONGODB_URL` at them and create the topics
  and indexes there). More than one replica of a data store is not supported.
- Not delivered: a compose file that builds an image, `secrets:` / `configs:`, `extends`, `profiles`, binary or
  too big files, paths outside the project, the Docker socket, `privileged`, `network_mode`, secret-looking
  variables that are not a data store's password, Mia-Platform's secrets of the stack folder (its variables only feed
  `${VAR}` interpolation).
- A password inside a JSON/YAML config file, or on a store's command line, is warned about, not moved.
- The Fast Data Control Plane (pause/resume, initial load) and its RBAC are not part of the stack.
- A compose file with a single image keeps the older behaviour (one Container image Component, decision 25).

Source: the console-next repository, `docs/decisions.md` decisions 25 and 29,
`crates/console-api/src/delivery/stack.rs` and `delivery/compose.rs`. Fast Data on Mia-Platform Console:
https://docs.mia-platform.eu/docs/15.2.0/products/fast_data_v2/runtime_management/application_configuration
