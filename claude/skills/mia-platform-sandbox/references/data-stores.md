# Data stores in the Mia-Platform preview

The preview runner provides these stores. A store is provisioned when the project needs it: add its driver to the service's
dependency manifest, or write its init files. The runner starts it, gives the project its own slice, injects the connection as
environment variables and re-applies the init files on every start. You never install, start or create a server.

| Store | Triggered by | Connection env vars | Init files (idempotent, name order) | Isolation |
|---|---|---|---|---|
| PostgreSQL | a Postgres driver, or `db/init/*.sql` | `DATABASE_URL`, `PGHOST`/`PGPORT`/`PGUSER`/`PGPASSWORD`/`PGDATABASE`; Spring: `SPRING_DATASOURCE_*` | `db/init/*.sql` | own database |
| MySQL (MariaDB 10.11) | a MySQL/MariaDB driver (`mysql2`, `mysql`, `mariadb`, `PyMySQL`, `mysqlclient`, `mariadb-java-client`, `MySqlConnector`, `go-sql-driver/mysql`, ...), or `db/mysql/*.sql` | `MYSQL_URL`, `MYSQL_HOST`/`MYSQL_PORT`/`MYSQL_USER`/`MYSQL_PASSWORD`/`MYSQL_DATABASE`, `MYSQL_JDBC_URL`, `ConnectionStrings__MySQL` (+ `DATABASE_URL` and `SPRING_DATASOURCE_*` without another SQL store) | `db/mysql/*.sql` | own database |
| MongoDB | a Mongo driver (`mongodb`, `mongoose`, `pymongo`, `spring-data-mongodb`), or `db/init/*.js` | `MONGODB_URI` (also `MONGO_URL`), `MONGO_DB`; Spring: `SPRING_DATA_MONGODB_URI` | `db/init/*.js` (mongosh) | own database |
| Redis | a Redis client (`redis`, `ioredis`, `jedis`, `lettuce`) | `REDIS_URL`, `REDIS_HOST`/`REDIS_PORT`/`REDIS_DB`, `REDIS_KEY_PREFIX`; Spring: `SPRING_DATA_REDIS_*` | none | shared numbered db: prefix every key with `REDIS_KEY_PREFIX` |
| Neo4j | a Neo4j driver, or `db/init/*.cypher` | `NEO4J_URI`, `NEO4J_USER`, `NEO4J_PASSWORD`, `NEO4J_DATABASE`, `NEO4J_PROJECT`; Spring: `SPRING_NEO4J_*` | `db/init/*.cypher` | one shared database: store `NEO4J_PROJECT` on nodes and filter on it |
| SQLite | a SQLite driver, or `db/sqlite/*.sql` | `SQLITE_PATH`, `SQLITE_URL`, `SQLITE_JDBC_URL` (+ `DATABASE_URL` without Postgres) | `db/sqlite/*.sql` | own file |
| S3 buckets | `storage/buckets.json`, or an AWS S3 SDK | `AWS_ENDPOINT_URL`, `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_REGION`, `S3_FORCE_PATH_STYLE`, `S3_BUCKET_<NAME>`, `S3_BUCKET` when only one | `storage/buckets.json` | names `p-<project>-<name>`, path-style addressing |
| Kafka | `kafka/topics.json`, or a Kafka client (`kafkajs`, `spring-kafka`, `kafka-clients`, `confluent-kafka`, `aiokafka`, `sarama`, ...) | `KAFKA_BROKERS` / `KAFKA_BOOTSTRAP_SERVERS`, `KAFKA_TOPIC_PREFIX`, `KAFKA_TOPIC_<NAME>` per declared topic, `KAFKA_GROUP_PREFIX`, `KAFKA_CLIENT_ID`; Spring: `SPRING_KAFKA_*` | `kafka/topics.json` (`{"topics":[{"name":"orders","partitions":1}]}`, created before the service starts) | one shared broker: use `KAFKA_TOPIC_<NAME>` (prefixed names) and prefix consumer groups with `KAFKA_GROUP_PREFIX` |

Paths are relative to the service folder, e.g. `services/backend/db/init/001_schema.sql`.

## Rules

- Never hard-code a host, port, database, bucket, file path or credential, in config or code, and never invent a database name.
  Read the injected variables. Spring Boot needs no `spring.datasource.*` / `spring.data.*` connection properties at all.
- Do not "fix" a missing database by switching to a default one or turning on auto-creation.
- `vfs_scaffold(what="db", service="services/backend", engine=..., schema=...)` writes the init files:
  - postgres / mysql / sqlite: `tables[{name, columns[{name, type, primaryKey, identity, notNull, unique, default, references}], indexes}]`
    plus optional `seed`;
  - mongodb: `collections[{name, fields[{name, type, required}], indexes[{keys, unique}]}]` plus optional `seed`;
  - neo4j: `nodes[{label, unique[], indexes[[...]]}]` plus optional `seed`.
- `vfs_scaffold(what="storage", service=..., buckets=[{name, versioning}])` declares S3 buckets.
- Kafka: declare every topic in `kafka/topics.json` and send to `KAFKA_TOPIC_<NAME>`. A topic created on first send (auto-creation)
  makes that first send fail ("This server does not host this topic-partition") and does not show in Mia-Platform's Data tab.
- pgvector: a pgvector client (`pgvector`, `langchain-postgres`) or `vector(n)` / `CREATE EXTENSION vector` in `db/init` gets the
  extension in the project's PostgreSQL database before its init scripts.
- Init files run on every start, so keep them idempotent. To change a schema, add a new numbered file (`003_add_isbn.sql`) with
  `IF NOT EXISTS` / existence guards / upserts.
- A data-store problem shows in `vfs_preview_status (view: logs)` as lines such as `PostgreSQL 'p_x': applied 001_schema.sql`. "unavailable"
  means that store is not installed in this environment: tell the user, do not work around it.

## Stores in Docker

Data stores declared in a service's compose file, or run as an image / Dockerfile service (mongo, postgres,
mysql/mariadb, redis/valkey, neo4j, kafka/redpanda, minio), show in Data under "In Docker" and in `vfs_data`
under `docker` (id `d-…`, status running / stopped / docker-off / not-run, never credentials). The data tools take
`docker: "d-…"`; writes, undo and restore points work as for Mia-Platform's own stores. They need Docker on in the sandbox.
