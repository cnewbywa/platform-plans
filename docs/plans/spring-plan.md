# Architecture Plan: Spring Boot / MongoDB / Pinot Microservices Platform

Nov 15, 2026 · [@cnewbywa](https://github.com/cnewbywa)

## Overview

This is a second implementation of the same platform, built to try different technologies: Spring Boot instead of Micronaut, Gradle instead of Maven, MongoDB instead of PostgreSQL, Apache Pinot instead of ClickHouse and Apache Pulsar instead of Kafka. The UI, OAuth2 setup, Docker, Kubernetes, AWS target and GitHub workflow stay the same as in the Micronaut plan. This is a plan only; nothing is implemented yet.

| Area              | Micronaut plan            | This plan                             | Notes                                                                     |
|-------------------|---------------------------|---------------------------------------|---------------------------------------------------------------------------|
| Backend framework | Micronaut 5.2             | Spring Boot 4.2.x                     | 4.2.0 GA on 19 Nov 2026 (Spring Framework 7.1, OSS support to Dec 2027)   |
| Language          | Java 25                   | Java 25                               | Virtual threads, ScopedValue, records, sealed types                       |
| Build             | Maven                     | Gradle 9.9.x, Kotlin DSL              | Kotlin only in build scripts; application code is Java                    |
| Native            | GraalVM (Liberica NIK)    | Liberica NIK + Spring AOT             | Same distribution choice                                                  |
| Service database  | PostgreSQL                | MongoDB 8.0                           | One database per service; replica set for transactions and change streams |
| Reporting         | ClickHouse                | Apache Pinot                          | Real-time upsert tables fed from the event stream                         |
| Messaging         | Kafka                     | Apache Pulsar 5.0 LTS                 | Events, CDC and enrichment functions                                      |
| CDC               | Debezium on Kafka Connect | Debezium MongoDB source via Pulsar IO | Outbox via Debezium's MongoDB outbox router                               |
| MCP               | Micronaut MCP             | Spring AI 2.1 MCP server              | Same two servers and rules                                                |
| Tests             | JUnit 6                   | JUnit 6                               | Testcontainers, ArchUnit                                                  |
| UI                | React 19.3                | React 19.3                            | Unchanged                                                                 |
| Auth              | Keycloak + BFF            | Keycloak + BFF                        | BFF built with Spring Security                                            |
| Runtime           | Compose, Kubernetes, AWS  | Compose, Kubernetes, AWS              | Different operators for the new data stack                                |

Versions checked on 29 Nov 2026, preferring an LTS line wherever a project has one (Java 25, Pulsar 5.0, Node 26); confirm the latest patch releases at project start. Spring AI 2.1.0 went GA on 20 Nov 2026 and is built on Spring Boot 4.2. MongoDB stays on 8.0 because the Percona Operator does not yet ship Percona Server for MongoDB 9.0 (MongoDB 9.0 went GA on 29 Sep 2026). Pulsar 5.0 moved the built-in IO connectors to a separate repository, so the Debezium MongoDB source is pulled from there. Apache Pinot is on 1.6.0. Sources: [Spring Boot versions](https://www.herodevs.com/blog-posts/spring-boot-versions-eol-dates-and-latest-releases-april-2026), [Spring AI 2.0 GA](https://spring.io/blog/2026/06/12/spring-ai-2-0-0-GA-available-now/), [Gradle 9.8 release notes](https://docs.gradle.org/9.8.0/release-notes.html).

## Microservice architecture

Each domain service owns its own MongoDB database and talks to other services through REST contracts and Pulsar domain events, never through another service's collections. The browser reaches services only through the BFF; AI agents only through the two MCP servers.

![system architecture · Spring Boot, MongoDB, Pulsar, Pinot](images/spring-plan/media/image1.png)

system architecture · Spring Boot, MongoDB, Pulsar, Pinot

The layout matches the Micronaut plan; only the data path changes: MongoDB change streams go through Debezium into Pulsar, enrichment functions flatten them, and Pinot ingests the result.

| Component                                                                                                            | Role                                                                                                                                               | Talks to                                |
|----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| bff-service                                                                                                          | Spring Security OAuth2 client, HttpOnly session cookie, proxies `/api/**` with the access token (Spring Cloud Gateway Server MVC with token relay) | Keycloak, gateway                       |
| Edge gateway                                                                                                         | Kubernetes Gateway API (Envoy Gateway)                                                                                                             | All services                            |
| Domain services (account, space, post, messaging, media, search, notification, moderation; see the Application plan) | Business logic, own MongoDB database, events via outbox                                                                                            | Own DB, Pulsar, other services via REST |
| enrichment functions                                                                                                 | Pulsar Functions (Java) that flatten and denormalize CDC documents for reporting                                                                   | Pulsar                                  |
| reporting-service                                                                                                    | Report APIs over a metric catalog; the only UI path to Pinot                                                                                       | Pinot broker                            |
| app-mcp                                                                                                              | MCP tools built only on application APIs                                                                                                           | Keycloak, gateway                       |
| reporting-mcp                                                                                                        | Read-only MCP access to Pinot reporting tables                                                                                                     | Keycloak, Pinot broker                  |
| Keycloak                                                                                                             | OAuth2/OIDC authorization server, token exchange (RFC 8693)                                                                                        | All of the above                        |

**Service rules**

- Database per service; no shared collections, no shared domain code.

- Synchronous calls use Spring HTTP interface clients (`@HttpExchange`) generated from OpenAPI, with timeouts, retries and a circuit breaker (Resilience4j). Prefer events.

- Every service validates the JWT itself (Spring Security resource server).

- OpenTelemetry tracing across HTTP and Pulsar, Micrometer metrics, JSON logs with trace and correlation IDs.

- Contracts (OpenAPI, AsyncAPI, Pulsar schemas) are framework-neutral and shared with the Micronaut plan where the domain is the same.

## Backend: Java 25, Spring Boot 4, virtual threads

Services are plain blocking Spring MVC code on virtual threads, with no WebFlux or Reactor in service code.

**Spring Boot conventions**

- Constructor injection, `@ConfigurationProperties` records, JSpecify nullability (Spring Framework 7 default).

- Feature-based packages, each with controller, service, repository and DTOs; errors as RFC 9457 `ProblemDetail`.

- Starters: web, validation, security (resource server, OAuth2 client in the BFF), data-mongodb, actuator, OpenTelemetry, Spring for Apache Pulsar, springdoc-openapi.

- Java 25 idioms as in the Micronaut plan: records, sealed types with pattern-matching `switch`, `ScopedValue`, no preview features.

**Records, builders, no Lombok**

- Records by default for DTOs, events, commands, query results, `@ConfigurationProperties`, value objects, MCP tool inputs and simple MongoDB documents (`@Id` and `@Version` on record components); validation in the compact constructor.

- Plain classes for services and other beans, and for behaviour-heavy aggregates with many fields; sealed interfaces instead of inheritance.

- Builders and withers via RecordBuilder (compile-time annotation processor, plain generated source, native-friendly), used only for records with many or optional fields or frequent copies.

- Lombok is banned: records cover its use cases, and it depends on compiler internals that break with new JDKs.

**Virtual threads**

- `spring.threads.virtual.enabled=true`: Tomcat requests, `@Async`, scheduling and listener containers run on virtual threads.

- Fan-out calls use a virtual-thread-per-task executor from the platform starter.

- Pulsar `Key_Shared` subscriptions keep per-key ordering while still processing keys in parallel.

- Virtual threads add no database capacity: size the MongoDB driver connection pool deliberately and bulkhead expensive calls (Pinot queries especially).

- Monitor pinning and executor metrics with JFR and Micrometer.

**Testing**

- JUnit 6 (Spring Framework 7 baseline), AssertJ, Mockito only at boundaries.

- Slices: `@WebMvcTest`, `@DataMongoTest`; full `@SpringBootTest` with Testcontainers via `@ServiceConnection` (MongoDB replica set, Pulsar, Keycloak); Pinot through a generic container on its quick-start image.

- Awaitility for CDC and event end-to-end tests, ArchUnit for layering, JaCoCo coverage gate.

## Gradle build and shared platform

Gradle's equivalent of the shared Maven parent is a set of published convention plugins plus a version catalog, with Spring Boot starters for shared runtime code. A service's `build.gradle.kts` applies one plugin and lists its starters.

| Module                           | What it provides                                                                                                                                                                                                                                                                                                         |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `platform-catalog`               | Published version catalog (`libs.versions.toml`): Spring Boot BOM, Spring AI BOM, internal libraries, Testcontainers                                                                                                                                                                                                     |
| `java-conventions` plugin        | Framework-neutral: Java 25 toolchain, JUnit 6, JaCoCo, Spotless, Error Prone + NullAway, dependency locking, banned dependencies (no direct Reactor dependency, though libraries such as the MCP SDK may bring it in transitively; no WebFlux or Lombok in services), RecordBuilder annotation processor, CycloneDX SBOM |
| `spring-boot-conventions` plugin | Applies `java-conventions`, Spring Boot plugin, Spring Boot BOM, GraalVM native build tools; no image building (images come from the shared Dockerfile templates; `bootBuildImage` is used only in the DevOps plan's comparison experiment)                                                                              |
| `platform-starter-core`          | Virtual-thread defaults, ScopedValue request context, ProblemDetail handling, JSON logging, OpenTelemetry, JWT resource server, role mapping, token-exchange client                                                                                                                                                      |
| `platform-starter-mongo`         | MongoDB client defaults, transaction manager, outbox document and publisher, index and migration helpers (Mongock)                                                                                                                                                                                                       |
| `platform-starter-pulsar`        | Topic naming, schema registration, `Key_Shared` defaults, dead-letter policy, idempotent consumer with inbox collection                                                                                                                                                                                                  |
| `platform-starter-mcp`           | Spring AI MCP server defaults, OAuth protected-resource metadata, tool audit log, rate limiting                                                                                                                                                                                                                          |
| `platform-test`                  | Testcontainers definitions, token helper, MCP test client, shared ArchUnit rules                                                                                                                                                                                                                                         |

- Plugins are written in Kotlin DSL as precompiled script plugins in an included `build-logic` build, published to GitHub Packages.

- Configuration cache and build cache on by default; the Gradle wrapper is pinned per repo.

- Starters ship `@AutoConfiguration` classes with AOT runtime hints, so services inherit native compatibility.

- Renovate opens PRs in service repos for new platform, catalog and plugin versions.

## Native images

All Spring Boot services, including the BFF and both MCP servers, ship as native images built with Spring AOT and Liberica NIK 25.

- Build with the GraalVM native build tools Gradle plugin (`nativeCompile`, `nativeTest`); images come from the shared `java-native` Dockerfile template, not `bootBuildImage` or Paketo buildpacks, whose Ubuntu bases would bypass the runtime-base rules.

- Spring AOT processes the application at build time; custom reflection or resources need `RuntimeHintsRegistrar` classes, kept in the platform starters for shared code.

- Spike early on the libraries most likely to need extra hints: Pulsar client, MongoDB driver with Debezium outbox payloads, Spring AI MCP, Pinot Java client, OpenTelemetry exporters.

- JVM mode is the inner loop; CI runs `nativeTest` for a tagged subset and smoke tests against native containers (health, auth, a CRUD flow, reporting-mcp read-only checks).

- Native builds run on main, labeled PRs and nightly; amd64 and arm64 images are built on matching runners because native images cannot be cross-compiled.

- Keep a JVM image variant as fallback and for profiling. Consider Spring Boot's JVM AOT cache (CDS / Leyden) as a lighter alternative for services where native gains are small.

## Messaging with Apache Pulsar

One Pulsar cluster carries domain events, raw CDC streams and enriched reporting streams, separated by namespace, permissions and per-namespace policies.

| Namespace       | Content                                                | Producer                            | Consumers                 |
|-----------------|--------------------------------------------------------|-------------------------------------|---------------------------|
| `app/events`    | Domain events (public contract), e.g. `post-published` | Debezium MongoDB outbox router      | Subscribing services      |
| `app/cdc`       | Raw document changes per collection                    | Debezium MongoDB source (Pulsar IO) | Enrichment functions only |
| `app/reporting` | Flattened, denormalized records keyed by primary key   | Pulsar Functions                    | Pinot real-time tables    |

- Services use Spring for Apache Pulsar: `PulsarTemplate` and `@PulsarListener`, with typed schemas registered in Pulsar's built-in schema registry (backward compatibility).

- Event versioning: Pulsar's schema registry is the mechanism for compatible changes. Its backward-compatibility check accepts changes such as a new optional field, and each message carries its schema version. A breaking change is a new event on a new topic, such as `post-published-v2`; the producer publishes both until every consumer has moved, then the old topic is retired.

- `Key_Shared` subscriptions keep ordering per aggregate while scaling consumers; events are keyed by aggregate ID.

- Retries with a retry-letter topic, a dead-letter topic per subscription, idempotent consumers (inbox collection keyed by event ID).

- `app/reporting` topics are partitioned by primary key, which Pinot upsert tables require.

- Tiered storage offloads older segments to S3 on AWS; retention is set per namespace.

- Services never consume `app/cdc`; it mirrors internal document shapes.

## Data: MongoDB, CDC and Apache Pinot

Each service stores its aggregates as MongoDB documents; Debezium streams document changes into Pulsar, enrichment functions flatten and denormalize them, and Pinot real-time upsert tables serve reporting.

**MongoDB per service**

- MongoDB 8.0 as a replica set (single-node locally), required for multi-document transactions and change streams.

- Model each aggregate as one document; reference other aggregates by ID, never embed another service's data.

- Schema evolution via a `schemaVersion` field plus Mongock migrations; JSON Schema validators on collections; indexes declared in code and checked in tests.

- Outbox: the event document is written to an `outbox` collection in the same transaction as the aggregate.

- Outbox retention: each outbox document is deleted in the same transaction that inserts it, so the collection stays empty. The change stream's insert event still carries the full document, and the outbox router ignores the delete. Nothing needs cleaning up, and event payloads never linger in the database for erasure to find. The early spike on Debezium outbox payloads confirms this; if it fails, a TTL index removes outbox documents after 24 hours instead.

- Licence: MongoDB Community Server is under the SSPL, which is fine for using it as an application database.

**CDC pipeline**

1.  Debezium MongoDB source (Pulsar IO) reads change streams per service database; the outbox router publishes events to `app/events`, collection changes go to `app/cdc`.

2.  Pulsar Functions (Java) flatten nested documents, add dimension fields and key records by primary key into `app/reporting`.

3.  Pinot REALTIME tables with `upsertConfig` (full or partial upsert, comparison column = change timestamp, soft deletes) ingest from `app/reporting`.

**Pinot reporting layer**

- Wide, denormalized fact tables for fast aggregations; small dimension tables for lookups. Avoid relying on heavy joins.

- Schemas and table configs are versioned as JSON in the `data-platform` repo and applied by a CI job.

- Deep store on local disk locally and S3 on AWS.

- Upsert tables need the stream partitioned by primary key, and upsert metadata uses server memory: size servers for the number of live keys.

**Lockstep rule.** A document-shape change ships with its enrichment-function change and a contract test in the owning service repo; Pinot schema changes go to `data-platform` with a matching test. CDC uses an allowlist, not a denylist: each Debezium source captures only listed collections (collection.include.list) and drops every other field with field.exclude.list, and the enrichment functions copy only allowlisted fields into app/reporting. Debezium's MongoDB connector has no field include list, so the exclude list is generated at build time from the collection's JSON Schema validator minus the allowlist: a new field stays excluded until someone allowlists it. The validators set additionalProperties to false (allowing \_id), so a field missing from the schema cannot be written at all and so can never slip past the exclude list. Never captured: message bodies and attachments, organization statuses, MFA and session data, email addresses and display names (reporting uses stable hashed IDs). A contract test writes a document with every schema field and fails if a field outside the allowlist appears in app/cdc or in a Pinot schema.

## Data reconciliation

CDC failures are usually silent, so the reporting data in Pinot is checked against the service databases continuously and on a schedule, with a documented repair path.

| Check                                                                                                                                            | Frequency  | What it catches                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|------------|--------------------------------------------------|
| Pipeline health: Debezium source status and lag, Pulsar subscription backlog, Pinot ingestion lag, dead-letter topic counts                      | Continuous | Stopped or slow components                       |
| End-to-end freshness: each service writes a heartbeat document every 30 s (Debezium heartbeat); a check compares its timestamp in Pinot with now | Continuous | Stuck pipeline even when components look healthy |
| Counts and key totals per collection and time bucket (e.g. posts by day and audience, reactions by day)                                          | Hourly     | Missing or duplicated data, most bugs            |
| Bucketed checksums: hash of `id + version` per key range on both sides, drill down to keys when a bucket differs                                 | Daily      | Individual missing, stale or undeleted records   |

- **Watermark:** only documents last changed before now minus a safety margin are compared, so in-flight changes cause no false alarms. Soft deletes and the source version are part of the comparison.

- **Comparison layer:** Pinot holds only flattened records, so the checker reuses the enrichment functions' flattening code (a shared library) to compute the expected rows from the service's data.

- **Ownership:** each service exposes an internal, authenticated reconciliation endpoint returning its own counts and bucket checksums (provided by `platform-starter-mongo`); nothing reads a service's database directly.

- **Checker:** a `reconciliation` Kubernetes CronJob in `spring-platform/data-platform` calls the endpoints, queries Pinot with the read-only principal, and publishes results as Prometheus metrics with alerts on mismatch.

- **Repair:** Debezium incremental snapshots (via a signal collection) re-read a collection or key range while streaming continues; Pinot upsert tables make the replay idempotent. Steps live in a runbook referenced by the `app-cdc-change` skill.

- **Tests:** the end-to-end CDC tests in CI run a small reconciliation (write, wait for the watermark, assert matching checksums).

## Backups and restore

Backups are configured in every environment as part of a complete setup, even if they are rarely exercised. Targets for prod: RPO 5 minutes for service databases, RTO 1 hour; the test environment uses shorter retention.

| Component                     | Local (Compose)                                            | Kubernetes                                                                                                                                                          | AWS                                                                                | Retention (prod)                                                     |
|-------------------------------|------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| MongoDB (services)            | Nightly `mongodump` container writing to `./.data/backups` | Percona Operator for MongoDB with Percona Backup for MongoDB: scheduled snapshots + oplog-based point-in-time recovery to S3-compatible storage (SeaweedFS locally) | Atlas Cloud Backup with continuous PITR, or the Percona setup on EKS writing to S3 | 35 days PITR, 12 monthly snapshots                                   |
| Keycloak database             | Nightly `pg_dump`                                          | CloudNativePG `ScheduledBackup` + WAL archiving                                                                                                                     | RDS automated backups with PITR                                                    | 35 days                                                              |
| Pinot                         | Not backed up (rebuildable)                                | Segments live in the deep store (versioned S3-compatible bucket); schemas and table configs in Git                                                                  | S3 deep store with versioning and replication to the backup account                | 30 days of object versions                                           |
| Pulsar                        | Not backed up                                              | BookKeeper replication (write and ack quorum of 2 or more); tiered storage on versioned S3; metadata-store snapshots; namespaces, policies and schemas in Git       | Same on EKS, or StreamNative Cloud's managed durability                            | Namespace retention only                                             |
| Configuration and secrets     | Git                                                        | Git (GitOps); sealed-secrets key exported to a secure store                                                                                                         | Secrets Manager versioning; Terraform state in versioned S3                        | Indefinite                                                           |
| Cluster resources and volumes | —                                                          | Optional Velero for PVs and namespace resources                                                                                                                     | Velero to S3, or AWS Backup for EBS                                                | 14 days                                                              |
| OpenFGA database              | Nightly pg_dump                                            | CloudNativePG ScheduledBackup + WAL archiving                                                                                                                       | RDS automated backups with PITR                                                    | 35 days                                                              |
| Object storage (media)        | Not backed up (demo media is reseeded)                     | SeaweedFS replication plus a nightly rclone copy to a second bucket                                                                                                 | S3 versioning and replication to the backup account                                | 35 days of object versions; erased media is purged from versions too |

- **Operator choice:** the Percona Operator is preferred over the MongoDB Community Operator because it includes backup and point-in-time recovery.

- **Encryption and isolation:** backups encrypted with KMS keys; prod backups in a separate AWS account with an AWS Backup Vault Lock.

- **Pinot can always be rebuilt** from MongoDB through Debezium incremental snapshots and re-ingestion; the deep store only shortens recovery time.

- **Restore order:** restore a service database, then reset the Debezium connector (the old change-stream resume token is no longer valid) and run an incremental snapshot so Pulsar and Pinot catch up; upsert tables deduplicate by key.

- **Runbook and drills:** a restore runbook per component in the `deploy` repo; a quarterly restore drill is defined (restore into a scratch namespace, run reconciliation against it) even if not yet scheduled.

- **Monitoring:** alert when the last successful backup or oplog upload is older than its expected interval.

## MCP servers with Spring AI

The same two MCP servers as in the Micronaut plan, built with Spring AI 2.1's MCP server starter (`spring-ai-starter-mcp-server-webmvc`, Streamable HTTP at `/mcp`) and `@McpTool` methods running on virtual threads.

|                     | app-mcp                                                                 | reporting-mcp                                                      |
|---------------------|-------------------------------------------------------------------------|--------------------------------------------------------------------|
| Data access         | Application APIs only, via gateway and generated HTTP interface clients | Pinot broker query API, reporting tables only                      |
| Writes              | Narrow, idempotent tools behind `mcp:app:write`                         | Never                                                              |
| Auth scopes         | `mcp:app:read`, `mcp:app:write`                                         | `mcp:reporting:read`                                               |
| Downstream identity | Keycloak token exchange (RFC 8693), no token passthrough                | Dedicated Pinot user with READ permission on reporting tables only |
| Enforcement         | ArchUnit: no MongoDB driver on the classpath                            | Pinot access control, query timeouts, row limits                   |

**Common to both:** OAuth 2.1 resource servers (Spring Security) publishing Protected Resource Metadata (RFC 9728) with Keycloak as authorization server; per-user rate limits, audit log of each tool call, response size caps, pagination.

**reporting-mcp read-only layers**

1.  Pinot's query API cannot modify data; the MCP server never calls the controller API that manages tables.

2.  A dedicated Pinot principal with READ access to reporting tables only.

3.  Query options per request: timeout, result row limit; the server rejects anything but a single `SELECT`.

4.  Curated tools (`top_posts_by_period`, `engagement_by_day`) built on the reporting-service metric catalog, plus `list_tables`, `describe_table` and a parameterized `run_select`.

A negative-test suite proves the server cannot reach the controller API, other tables or other Pinot users' data.

## Frontend, auth and API style

The frontend and auth model are unchanged from the Micronaut plan, so the `frontend` and `web-common` code can be shared between both implementations.

- React 19.3, strict TypeScript 7, Vite 8, pnpm, React Compiler, TanStack Query, React Router or TanStack Router; Vitest, React Testing Library, MSW, Playwright, axe.

- Keycloak as OAuth2/OIDC provider; the SPA authenticates through the BFF session cookie and never handles tokens.

- APIs are REST with OpenAPI (springdoc generates the specs). Reporting uses a metric catalog in reporting-service: named reports as cacheable `GET` endpoints, a validated `POST /reports/query` for flexible slices, async export jobs for large results.

- GraphQL is not planned; if the UI later needs many differently shaped aggregate screens, add Spring for GraphQL in the BFF only.

## Runtime: Docker Compose, Kubernetes, AWS

The same three environments as the Micronaut plan (local, an AWS test environment, AWS prod), with operators and managed services swapped for the new data stack.

| Concern                     | Local Compose                                                              | Kubernetes (kind/k3d, EKS)                                       | AWS managed option                                       |
|-----------------------------|----------------------------------------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------|
| MongoDB                     | Single-node replica set                                                    | Percona Operator for MongoDB (includes backup and PITR)          | MongoDB Atlas on AWS over PrivateLink                    |
| Pulsar                      | Standalone mode (one container)                                            | Apache Pulsar Helm chart (brokers, BookKeeper, metadata store)   | StreamNative Cloud on AWS, or self-hosted on EKS         |
| Pinot                       | All-in-one quick-start container                                           | Pinot Helm chart (controller, broker, server, minion, ZooKeeper) | StarTree Cloud, or self-hosted on EKS with S3 deep store |
| Debezium + Pulsar Functions | Run inside Pulsar standalone                                               | Pulsar Functions worker / IO connectors in the cluster           | Same as Kubernetes                                       |
| Keycloak                    | Container with realm import                                                | Keycloak operator                                                | Keycloak on EKS, database on RDS Postgres                |
| Valkey                      | Container                                                                  | StatefulSet                                                      | Amazon ElastiCache for Valkey                            |
| OpenFGA                     | Container with a PostgreSQL store (shared with Keycloak's database server) | OpenFGA Helm chart                                               | OpenFGA on EKS, store on RDS                             |
| Media storage               | SeaweedFS (S3 API)                                                         | SeaweedFS Helm chart                                             | S3 with CloudFront for signed media links                |
| OpenSearch                  | Single node                                                                | OpenSearch operator                                              | Amazon OpenSearch Service, or the operator on EKS        |
| Go media workers, ClamAV    | Containers (Pulsar adapter selected)                                       | Deployments                                                      | Same as Kubernetes                                       |
| Mail                        | Mailpit                                                                    | Mailpit                                                          | Mailpit until email sending arrives in a later phase     |

- **Persistence:** bind mounts under `./.data/{mongo,pulsar,pinot,keycloak,seaweedfs,opensearch}` locally; hostPath / local-path volumes on kind; EBS gp3 and S3 (Pulsar tiered storage, Pinot deep store) on AWS.

- **Memory:** Pulsar plus Pinot is heavier than Kafka plus ClickHouse; Compose profiles (`core`, `reporting`, `mcp`) let you start only what you need.

- **Kubernetes:** Kustomize base and overlays (`local`, `aws-test`, `aws-prod`), Gateway API, NetworkPolicies (reporting-mcp reaches only the Pinot broker, Keycloak and Valkey; app-mcp only the gateway, Keycloak and Valkey; each service its own MongoDB, Pulsar, Keycloak, OpenFGA and Valkey, plus only what it declares: the services it calls, SeaweedFS and ClamAV for media, OpenSearch for search; policies are default-deny and generated from declared dependencies, and the kind smoke test fails if a declared call is blocked; every pod may also reach cluster DNS (port 53) and the OpenTelemetry collector, and the monitoring namespace may scrape metrics ports).

- **AWS:** EKS in one EU region (default eu-north-1, Stockholm) with Karpenter and Graviton nodes, Terraform or OpenTofu in `infra-aws`, Secrets Manager with External Secrets, Argo CD GitOps, GitHub OIDC for deploys. aws-test arrives in phase 7; aws-prod stays code only.

**Current operating mode:** for now the main running environment is local (Docker Compose in WSL2, kind for Kubernetes testing). The AWS setup in this plan is the full target; what actually runs on AWS follows the free-tier operating mode in the [DevOps Plan](https://claude.ai/artifact/UX1kgU6VfGGg1rKrYZarZj): an on-demand test environment on a single instance, created only when needed, and prod kept as code until a budget is set aside.

## Load balancing, high availability and shared cache

In AWS every tier runs as multiple instances behind a load balancer, MongoDB runs as a three-member replica set, and service instances share a Valkey cache.

| Tier                       | AWS setup                                                                                                                                                    | Local / kind equivalent                                       |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| Frontend                   | React build on S3 behind CloudFront (TLS via ACM, caching at the edge); `/api` and `/mcp` paths routed to the load balancer                                  | nginx container                                               |
| Load balancer              | Application Load Balancer via the AWS Load Balancer Controller, with AWS WAF; it forwards to Envoy Gateway, so routing rules stay in Gateway API resources   | Envoy Gateway only                                            |
| Services, BFF, MCP servers | At least 2 replicas each, spread across AZs (topology spread constraints, PodDisruptionBudgets), HPA scaling                                                 | 1 replica, 2 for failover tests                               |
| MongoDB                    | Replica set of 3 members across AZs (primary + 2 secondaries; two data nodes alone cannot elect a primary after a failure) via the Percona Operator or Atlas | Single-node replica set; 3 members on kind for failover tests |
| Shared cache               | Amazon ElastiCache for Valkey, cluster mode with a replica per shard, TLS and auth                                                                           | Valkey container                                              |

**Shared cache usage (Valkey)**

- BFF sessions with Spring Session Data Redis, so any BFF instance can serve any user and instances can be replaced freely.

- Shared rate-limit counters and idempotency keys for the MCP servers and APIs.

- Read-through caching of slow-changing data with Spring Cache on the Redis/Lettuce client; short TTLs, and entries evicted by domain events from Pulsar so all instances stay consistent.

- The cache is never the source of truth; services work, more slowly, if Valkey is unavailable.

**Consequences for the design**

- All services stay stateless; no in-memory sessions or local caches that must agree across instances.

- MCP servers use Spring AI's stateless HTTP mode (or session affinity on the load balancer) so any instance can answer a request.

- The MongoDB driver and Debezium follow the primary automatically after an election; reads that can tolerate lag may use `secondaryPreferred`.

- Valkey is BSD-licensed and Redis-protocol compatible; Valkey is added to Compose, Kubernetes manifests, NetworkPolicies, backups (configuration only; cache data is not backed up) and the `data` skill plugin.

## EU region and personal data removal

All AWS resources run in one EU region (default `eu-north-1`, Stockholm), and personal data can be removed on request from every place it is copied to: service databases, Pulsar, Pinot, caches, logs and backups.

- **Region:** EKS, MongoDB (Atlas EU region or Percona on EKS), Pulsar, Pinot, ElastiCache, S3, logs and backups stay in the EU; the backup account copies within the EU (e.g. `eu-central-1`). An AWS Organizations policy blocks non-EU regions.

- **Minimize copies:** domain events carry IDs, not personal data, where possible; enrichment functions drop or pseudonymize personal fields before Pinot (stable hashed IDs instead of names and emails); logs and traces contain no personal data (enforced by a log-masking filter in `platform-starter-core`).

- **Erasure workflow:** `account-service` owns it. A user's own account deletion (after the 14-day grace period) or an admin request publishes `subject-erasure-requested` on Pulsar. Each service deletes or anonymizes that person's documents and answers with `subject-erased`; the request is complete when every registered service has answered, with an alert well before the one-month GDPR deadline.

- **Propagation:** CDC carries the deletes through Pulsar to Pinot, where upsert tables apply them as deletes and compaction physically removes the old records; `app/cdc` and `app/reporting` namespaces use short retention (7 days) and tiered storage excludes them; Valkey keys for the person are evicted; Keycloak deletes the user account.

- **Backups:** backups expire within their retention (35 days). A ledger of erased subject IDs (no personal data) is kept, and the restore runbook re-applies all erasures after any restore.

- **Reconciliation** includes a check that erased subjects no longer appear in Pinot.

## Conventions

These conventions apply to every service, event, API and UI screen.

| Topic        | Convention                                                                                                                                                                                                                                                                                             |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IDs          | UUIDv7 everywhere (time-ordered, index-friendly, usable as pagination cursors), generated in the application; stored as MongoDB `UUID` (binary subtype 4), not strings                                                                                                                                 |
| Time         | Instants stored in UTC (MongoDB `Date`, Java `Instant`); APIs and events use ISO 8601 with offset (`2026-11-16T05:46:00Z`); where local time matters (e.g. a scheduled appointment) the IANA time zone is stored too; the UI shows local time with `Intl.DateTimeFormat` in the user's time zone       |
| Pagination   | Cursor (keyset) pagination on all list APIs: `?limit=50&after=<cursor>` returns items plus `nextCursor`; the UI loads the next page as the user scrolls (TanStack Query `useInfiniteQuery`, an IntersectionObserver trigger, TanStack Virtual for long lists); large reports use async exports instead |
| UI languages | English, Finnish and Swedish                                                                                                                                                                                                                                                                           |

**Internationalization**

- Frontend: react-i18next (or FormatJS) with ICU message format and one file per locale (`en`, `fi`, `sv`) in `web-common`; the language comes from the user profile, falling back to the browser setting; dates, numbers and currencies through the `Intl` APIs.

- APIs return error codes in `ProblemDetail`; the UI translates them, so the backend does not return user-facing text.

- Backend-generated text (emails, exports, notifications) uses Spring `MessageSource` bundles in the same three languages.

- User-entered content that must exist in several languages is stored as a per-locale map (e.g. `{"en": …, "fi": …, "sv": …}`).

- Sorting and search use MongoDB collations with `fi` or `sv` locales so å, ä and ö sort correctly.

- Keycloak login and account pages use a theme with all three languages.

**Rolling deployments.** Because at least two instances run during every rollout, document changes follow expand-then-contract (readers accept old and new `schemaVersion`), APIs and events keep the previous version until all consumers move, and scheduled jobs run as Kubernetes CronJobs or behind a distributed lock (ShedLock with MongoDB).

**Decided during app planning:** authorization uses OpenFGA relationships, and organizations and groups are spaces in `space-service` (see the Application plan). Cross-service workflows are choreographed with events through the outbox, with no saga orchestrator; each long-running workflow, such as erasure, account deletion or media processing, keeps its state in the service that owns it. Service-to-service calls carry the caller's identity: a service exchanges the incoming token for one scoped to the target service (Keycloak token exchange), background jobs use client-credentials tokens, and there is no mTLS mesh in phase one. **Added alongside the app layer:** observability backends and SLOs, load and security testing, data retention, multi-repo local development and AWS cost controls; canary releases come later and there are no feature flags. Cross-region disaster recovery is out of scope.

## GitHub repositories and Actions

Code lives in public repositories under a personal GitHub account, in a hybrid layout: one monorepo per implementation holds its platform libraries and all its services, and a few shared repos hold what both implementations use. Each service still has its own image, version, CI path and deployment.

| Repo                                        | Contents                                                                                                                                                                                                                                                                                                             |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `spring-platform` (this implementation)     | Monorepo: `build-logic/` (Gradle convention plugins, version catalog), `platform/` (starters, test libs), `services/<name>/` for all 12 services (code, Mongock migrations, Debezium config, enrichment functions), `data-platform/` (Pinot schemas and table configs, Pulsar namespace policies), service generator |
| `micronaut-platform` (other implementation) | Same structure for the Micronaut services                                                                                                                                                                                                                                                                            |
| `frontend`                                  | React app and `web-common` (shared)                                                                                                                                                                                                                                                                                  |
| `media-workers`                             | Go media processing workers (shared)                                                                                                                                                                                                                                                                                 |
| `contracts`                                 | OpenAPI and AsyncAPI specs, OpenFGA model; generated Java clients and TS types (shared)                                                                                                                                                                                                                              |
| `deploy`                                    | Compose files, Kustomize, operator CRs, Keycloak realm, one folder per implementation (GitOps source)                                                                                                                                                                                                                |
| `infra-aws`                                 | Terraform / OpenTofu (shared)                                                                                                                                                                                                                                                                                        |
| `ai-skills`                                 | Claude Code plugin marketplace (shared)                                                                                                                                                                                                                                                                              |
| `.github`                                   | Reusable workflows, templates, project landing page                                                                                                                                                                                                                                                                  |

- CI in the monorepo builds and deploys only the services a change touches (path filters plus Gradle's project graph and build cache); each service is tagged and released separately with release-please in monorepo mode.

- Repos carry topics only (custom properties are organization-only); a GitHub Project board tracks work across all repos.

- New services are created with a generator task inside the monorepo instead of a template repo.

<!-- -->

- End-to-end and performance tests for both implementations live in a separate shared `system-tests` repo (see the [DevOps Plan](https://claude.ai/artifact/UX1kgU6VfGGg1rKrYZarZj)).

<!-- -->

- `gradle-ci.yml`: `gradle/actions/setup-gradle` with build cache, unit tests, Testcontainers integration tests, ArchUnit, coverage gate.

- `native-build.yml`: Liberica NIK setup, `nativeTest`, native image on amd64 and arm64 runners, built in the shared java-native template (Debian 13 stage) and smoke-tested as the runtime container, on labeled PRs as well as main.

- Container publishing, release-please, CodeQL, Renovate, rulesets and GitOps deploys work as in the Micronaut plan.

## AI skills

This plan reuses the shared skill layers from the DevOps plan's AI skills section unchanged and adds only new framework, build and data plugins, which is what the layered design was for.

| Plugin                  | Status            | Skills                                                                                                                                                                            |
|-------------------------|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `core`                  | Reused            | coding-standards, secure-coding, testing-principles, git-workflow, api-design, event-design, mcp-design                                                                           |
| `java`                  | Reused + extended | java25, junit6, graalvm-native, maven-build, new: gradle-build (Kotlin DSL, convention plugins, catalogs)                                                                         |
| `typescript, react, go` | Reused            | Unchanged                                                                                                                                                                         |
| `spring`                | New               | spring-boot4, spring-test, spring-data-mongodb, spring-pulsar, spring-security, spring-ai-mcp, spring-native-aot                                                                  |
| `data`                  | Extended          | new: mongodb-modeling, debezium-mongodb, pulsar-ops, pulsar-functions, pinot                                                                                                      |
| `infra`                 | Reused            | docker, k8s-operators, github-actions                                                                                                                                             |
| `app-spring`            | New               | app-architecture (shared text with the Micronaut app where the domain matches), app-backend-binding for Spring, app-cdc-change for the Mongo/Pulsar/Pinot pipeline, app-local-env |

- Spring repos enable `core`, `java`, `spring`, `data`, `app-spring`, `review`; the frontend and `media-workers` keep the plugins listed in the DevOps plan.

- Framework plugins never reference each other; `micronaut` and `spring` sit side by side.

- Service overrides and ADRs work as in the DevOps plan; the non-negotiables mirror the Micronaut plan's, adapted: Java with Gradle Kotlin DSL for builds only, database per service, app-mcp never touches a database, reporting-mcp read-only, tests required, no preview features, every service passes the native build.

- The AI instruction files (AGENTS.md, plus CLAUDE.md, skills, ADRs, templates for Claude Code) are created at the start of implementation.

## Phases and risks

The Spring Boot implementation is phase 9 in Implementation phases (https://claude.ai/artifact/NWk7UV4YhP9nVa3eP5xp6S), started after the Micronaut release; the Pulsar-to-Pinot pipeline is the newest part and is spiked first.

Within phase 9 the order is: the Pulsar-to-Pinot and native spikes, then `spring-platform` build logic and starters, then the services in the phase 1–6 order (each slice done when its Playwright scenarios pass against Spring), then Kubernetes overlays and Argo CD apps for the Spring stack.

| Risk                                                                      | Mitigation                                                                                        |
|---------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Pinot upserts need key-partitioned streams and memory for upsert metadata | Partition `app/reporting` by key; size Pinot servers for live keys; spike at the start of phase 9 |
| Weak joins in Pinot                                                       | Denormalize in Pulsar Functions; dimension tables for small lookups                               |
| Nested MongoDB documents complicate CDC                                   | Flatten in enrichment functions; contract tests per collection                                    |
| Heavy local footprint (Pulsar + Pinot)                                    | Standalone and quick-start containers; Compose profiles                                           |
| Native-image hints for Pulsar, MongoDB, Spring AI                         | Native spike at the start of phase 9, hints in starters, JVM fallback image                       |
| Fewer engineers know Pulsar and Pinot than Kafka and ClickHouse           | Dedicated `pulsar-ops` and `pinot` skills; ADRs for every operational decision                    |
| MongoDB SSPL                                                              | Fine for application use; review before any commercial hosting use                                |
| Managed-service cost on AWS (Atlas, StreamNative, StarTree)               | Self-host on EKS for the test environment                                                         |
