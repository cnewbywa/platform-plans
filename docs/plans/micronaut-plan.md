# Architecture Plan: Micronaut / React Microservices Platform

Nov 15, 2026 · [@cnewbywa](https://github.com/cnewbywa)

## Overview

The platform is a set of Java 25 / Micronaut 5 microservices with a React 19 frontend, secured by OAuth2/OIDC, with PostgreSQL for transactions and ClickHouse for reporting, kept in sync by CDC. Everything runs in Docker locally and on Kubernetes, with data persisted to the local machine. Code lives in GitHub repositories and is built with GitHub Actions. AI skills are layered so that frameworks can be replaced later.

This is a plan only; nothing is implemented yet.

| Area              | Target                                | Notes                                                                                                                                                                                                                                 |
|-------------------|---------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Language          | Java 25                               | Virtual threads, ScopedValue, records, sealed types; no preview features                                                                                                                                                              |
| Backend framework | Micronaut 5.2.x (5.2.8 or later)      | Java 25 baseline, Jackson 3, JSpecify nullability; 5.2.8 (23 Nov 2026) carries Security and Servlet advisory fixes                                                                                                                    |
| Build             | Maven 3.10.x (Java only)              | No Gradle or Kotlin anywhere                                                                                                                                                                                                          |
| Native            | GraalVM for JDK 25                    | All Java services ship as native images                                                                                                                                                                                               |
| Frontend          | React 19.3 + TypeScript 7             | Vite 8, React Compiler, Node 26 LTS                                                                                                                                                                                                   |
| Backend tests     | JUnit 6                               | AssertJ, Testcontainers, ArchUnit                                                                                                                                                                                                     |
| Frontend tests    | Vitest + Testing Library              | MSW, Playwright, axe                                                                                                                                                                                                                  |
| Auth              | OAuth2 / OIDC via Keycloak            | BFF for the SPA, token exchange for MCP                                                                                                                                                                                               |
| OLTP              | PostgreSQL 19                         | One database per service                                                                                                                                                                                                              |
| Reporting         | ClickHouse 26.8 LTS                   | Fed by Debezium CDC through Kafka                                                                                                                                                                                                     |
| Messaging         | Kafka 4.4 (KRaft)                     | Domain events via outbox, plus CDC; Apache Kafka everywhere (no Confluent builds): the official apache/kafka image in Compose, Strimzi's images on Kubernetes, MSK on AWS; Kubernetes runs 4.3.2 until a Strimzi release supports 4.4 |
| Runtime           | Docker Compose, Kubernetes (kind/k3d) | Bind mounts / hostPath persistence                                                                                                                                                                                                    |
| Source control    | GitHub                                | Reusable Actions workflows, GHCR, GitHub Packages                                                                                                                                                                                     |

Versions checked on 29 Nov 2026, preferring an LTS line wherever a project has one (Java 25, Liberica NIK 25, Node 26, ClickHouse 26.8); confirm the latest patch releases at project start. Maven 3.10.0 went GA on 2 Oct 2026, while Maven 4 is still a release candidate (4.0.0-rc-7), so the build uses 3.10.x until 4.0 reaches GA. Strimzi 1.3.1, the latest release, supports Kafka up to 4.3.2; Kafka 4.4 support is on Strimzi's main branch for 1.4.0, so kind and aws-test run Kafka 4.3.2 until 1.4.0 ships, while Compose runs 4.4, and PostgreSQL 19 (GA 19 Nov 2026) is adopted once the Debezium and CloudNativePG releases in use list it as supported; until then 18 is the fallback. Sources: [Micronaut releases](https://micronaut.io/category/release-announcements/), [Micronaut 5](https://micronaut.io/category/micronaut-5/), [React 19.3](https://www.devx.com/coding/19-3-view-transitions-fragment-refs/).

## Microservice architecture

Each domain service owns its own PostgreSQL database and talks to other services through versioned REST contracts and Kafka domain events, never through another service's tables. The browser reaches services only through the BFF; AI agents reach them only through the two MCP servers.

![system architecture · clients, services, data stores](images/micronaut-plan/media/image1.png)

system architecture · clients, services, data stores

The two MCP servers (highlighted) are the only agent entry points: app-mcp goes through the gateway like the BFF, while reporting-mcp reads ClickHouse with a read-only user.

| Component                                                                                                            | Role                                                                                     | Talks to                               |
|----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|----------------------------------------|
| bff-service                                                                                                          | OIDC login for the SPA, HttpOnly session cookie, proxies `/api/**` with the access token | Keycloak, gateway                      |
| Edge gateway                                                                                                         | Kubernetes Gateway API (Envoy Gateway): routing, TLS, rate limits                        | All services                           |
| Domain services (account, space, post, messaging, media, search, notification, moderation; see the Application plan) | Business logic, own Postgres DB, publish events via outbox                               | Own DB, Kafka, other services via REST |
| reporting-service                                                                                                    | Report APIs for the UI; the only UI path to ClickHouse                                   | ClickHouse                             |
| app-mcp                                                                                                              | MCP tools for agents, built only on application APIs                                     | Keycloak, gateway                      |
| reporting-mcp                                                                                                        | Read-only MCP access to the curated reporting layer                                      | Keycloak, ClickHouse                   |
| Keycloak                                                                                                             | OAuth2/OIDC authorization server, token exchange (RFC 8693)                              | All of the above                       |

**Service rules**

- Database per service; no shared tables and no shared domain code.

- Synchronous calls use declarative Micronaut `@Client` interfaces generated from OpenAPI, with timeouts, retries and a circuit breaker. Prefer events where possible.

- Every service validates the JWT itself; the edge is not the only check.

- OpenTelemetry tracing across HTTP and Kafka, Micrometer metrics to Prometheus, JSON logs with trace and correlation IDs.

- Contracts (OpenAPI, AsyncAPI) are framework-neutral and checked by contract tests in CI, so a service can be rewritten in another framework without the others noticing.

## Backend: Java 25, Micronaut 5, virtual threads

Services are written in plain blocking Java running on virtual threads, not in reactive style. This keeps code simple and makes native images easier.

**Java 25 idioms**

- Records for DTOs, events and `@ConfigurationProperties`; sealed interfaces with pattern-matching `switch` for domain results and errors.

- `ScopedValue` for request context (user, tenant, correlation ID) instead of `ThreadLocal`.

- Unnamed variables, stream gatherers and module import declarations where they help.

- No preview features (structured concurrency stays out until it is final).

**Records, builders, no Lombok**

- Records by default for DTOs, events, commands, query results, configuration, value objects, MCP tool inputs and Micronaut Data entities (`@MappedEntity record`); validation in the compact constructor.

- Plain classes for services and other beans, and for behaviour-heavy aggregates with many fields; sealed interfaces instead of inheritance.

- Builders and withers via RecordBuilder (compile-time annotation processor, plain generated source, native-friendly), used only for records with many or optional fields or frequent copies.

- Lombok is banned: records cover its use cases, and it depends on compiler internals that break with new JDKs.

**Micronaut 5 conventions**

- Constructor injection, compile-time DI, Micronaut Serde (`@Serdeable`) rather than Jackson Databind, JSpecify nullability.

- Feature-based packages (`post/`, `feed/`), each with controller, service, repository and DTOs.

- Errors as RFC 9457 Problem Details.

- Modules: http-server-netty, security-jwt and security-oauth2, data-jdbc, flyway, serde, validation, openapi, micrometer, management, kafka, retry.

**Virtual threads**

- Controllers run on `@ExecuteOn(TaskExecutors.BLOCKING)` or `TaskExecutors.VIRTUAL`; nothing blocking runs on the Netty event loop (checked by ArchUnit).

- Fan-out calls (BFF aggregation, multi-call MCP tools) use a virtual-thread-per-task executor helper from the platform.

- Kafka keeps one consumer thread per partition for ordering; virtual threads only for side calls.

- Virtual threads add no database capacity: size HikariCP pools deliberately and put semaphore bulkheads around expensive calls (ClickHouse queries especially).

- Use `ReentrantLock` where a lock guards I/O; never pool virtual threads.

- Monitor `jdk.VirtualThreadPinned` and `jdk.VirtualThreadSubmitFailed` in JFR, and executor metrics in Micrometer.

**Testing**

- JUnit 6 with `@DisplayName`, `@Nested`, parameterized tests; AssertJ only; Mockito only at boundaries.

- Pyramid: plain unit tests, then `@MicronautTest` slices, then Testcontainers integration tests (Postgres, ClickHouse, Kafka, Keycloak) with shared singleton containers.

- Awaitility for CDC and Kafka end-to-end tests; ArchUnit for layering; JaCoCo coverage gate.

## Shared platform parent and starters

Every Micronaut service inherits one versioned platform: a framework-neutral Java parent, a Micronaut parent on top of it, and starter modules for shared components. A service's `pom.xml` only picks the parent version, its starters and its own dependencies.

| Module                      | What it provides                                                                                                                                                                                                                                                                                                                                                                                          |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `platform-java-parent`      | Framework-neutral: `maven.compiler.release=25`, Surefire/Failsafe on JUnit 6, JaCoCo thresholds, Spotless, Error Prone + NullAway, Maven Enforcer (Java 25, convergence, bans on `kotlin-stdlib`, Reactor as a direct dependency of service code (Micronaut brings it in transitively, which is allowed), Jackson Databind, Lombok), RecordBuilder annotation processor, `native` profile, CycloneDX SBOM |
| `platform-micronaut-parent` | Extends the Java parent; imports the Micronaut Platform BOM and `platform-bom`                                                                                                                                                                                                                                                                                                                            |
| `platform-bom`              | Versions of internal libraries and third-party libraries not in the Micronaut BOM                                                                                                                                                                                                                                                                                                                         |
| `platform-starter-core`     | Virtual-thread executor defaults, ScopedValue request context, Problem Details, JSON logging, OpenTelemetry + Micrometer, health, JWT resource server, role mapping, token-exchange client                                                                                                                                                                                                                |
| `platform-starter-data`     | JDBC + Hikari defaults, Flyway, outbox entity and publisher                                                                                                                                                                                                                                                                                                                                               |
| `platform-starter-kafka`    | Topic naming, idempotent consumer / inbox table, DLQ, schema-registry serde                                                                                                                                                                                                                                                                                                                               |
| `platform-starter-mcp`      | Sync MCP server on virtual threads, OAuth protected-resource metadata, tool audit log, rate limiting                                                                                                                                                                                                                                                                                                      |
| `platform-test`             | Testcontainers singletons (Postgres, ClickHouse, Kafka, Keycloak), token helper, MCP test client                                                                                                                                                                                                                                                                                                          |
| `platform-archrules`        | Shared ArchUnit rules: no blocking on the event loop, no database driver in app-mcp, layering                                                                                                                                                                                                                                                                                                             |

Starters ship default configuration (with `@Requires` conditions and overridable properties) and the native-image metadata for shared code, so services inherit native compatibility. The platform uses semantic versioning, is published to GitHub Packages, and Renovate opens upgrade PRs in every service repo.

## Native images

All Java services, including the BFF and both MCP servers, ship as GraalVM native images; infrastructure (Keycloak, Kafka, Kafka Connect, Postgres, ClickHouse) uses vendor images.

**Build**

- Micronaut Maven plugin + `native-maven-plugin` in the `native` profile of the parent; `docker-native` packaging.

- Multi-stage Dockerfile: GraalVM builder, distroless cc (Debian 13, nonroot) runtime, non-root.

- `-march=compatibility` for portable images; Quick Build (`-Ob`) for local iteration.

- Distribution: Liberica NIK 25 (BellSoft's build of GraalVM open source on Liberica JDK), which keeps a JDK 25 LTS line with quarterly security updates. GraalVM CE now ships monthly innovation releases rather than an LTS line; Oracle GraalVM adds G1 GC and PGO under the GFTC licence. Revisit if G1 or PGO becomes necessary.

**Compatibility**

- Micronaut compile-time DI, Serde and JSON Schema are native-friendly; avoid reflection-based libraries, runtime classpath scanning and dynamic `Class.forName`.

- Spike in phase 1 on the risky libraries: ClickHouse JDBC driver, MCP Java SDK, Kafka client, Flyway, Debezium outbox payloads, OpenTelemetry exporters.

- Use the GraalVM Reachability Metadata Repository; generate missing metadata with the tracing agent during integration tests and commit it under `META-INF/native-image/`.

**Testing and runtime**

- JVM mode is the fast inner loop; all JUnit tests run on the JVM.

- CI also runs a tagged subset (`@Tag("native")`) inside the native image, plus smoke tests against the native container with Testcontainers (health, auth, a CRUD flow, reporting-mcp write rejection).

- Native builds run in CI from phase 1 (main, labeled PRs, nightly) so problems surface early.

- Set the heap explicitly and measure throughput; keep a JVM image profile as fallback and for full JFR profiling.

- Lower memory requests, tighter startup probes and faster HPA scale-out in Kubernetes.

## Messaging: Kafka for events and CDC

One Kafka cluster carries both inter-service domain events and the CDC stream to ClickHouse, kept apart by topic prefix, ACLs and per-topic settings.

| Prefix                     | Content                         | Producer                                    | Consumers            |
|----------------------------|---------------------------------|---------------------------------------------|----------------------|
| `cdc.<service>.<table>`    | Raw row changes                 | Debezium table capture                      | ClickHouse sink only |
| `events.<service>.<event>` | Domain events (public contract) | Debezium outbox router (or direct producer) | Subscribing services |
| `commands.<service>.*`     | Async commands, only if needed  | Services                                    | Owning service       |

- Services never consume `cdc.*` topics: those mirror another service's internal tables.

- Default publishing is the transactional outbox (event written in the same DB transaction as the change). Direct `@KafkaClient` producers only for messages not tied to a DB change.

- Consumers: one consumer group per service, idempotent via inbox/dedupe table keyed by event ID, retries with backoff, a DLQ per consumer.

- Events keyed by aggregate ID so all events for one aggregate stay ordered in one partition.

- Apicurio Registry with Avro or JSON Schema, backward compatibility; AsyncAPI specs in `contracts`; a contract test checks every `events.*` topic has a registered schema.

- Strimzi `KafkaTopic` CRDs set retention and partitions per topic; `KafkaUser` ACLs per service (write own `events.<service>.*`, read only subscribed topics).

- One cluster is enough for now; split CDC and events into separate clusters only if CDC volume affects event latency.

## Data layer and CDC to ClickHouse

Each service's Postgres changes flow through one Debezium connector per database into Kafka, and the ClickHouse Kafka Connect sink lands them in a layered ClickHouse schema that only reporting-service and reporting-mcp read.

**PostgreSQL 19**

- One database per service; Flyway migrations owned by that service.

- `wal_level=logical`, a dedicated replication user, a publication limited to replicated tables, `REPLICA IDENTITY` where deletes need full rows.

- Watch replication-slot WAL growth (`pg_replication_slots`, `max_slot_wal_keep_size`).

**ClickHouse layers**

1.  `raw_<service>`: CDC landing tables, `ReplacingMergeTree(version)` keyed by primary key, Debezium LSN as version, `is_deleted` flag. Internal only.

2.  Materialized views transform raw into reporting tables and aggregates.

3.  `reporting`: curated, documented views (column comments carry business meaning); the only layer exposed to reporting-service and reporting-mcp.

**Lockstep rule.** A change to a replicated table ships in one PR in the owning service repo: the Postgres migration, the Debezium config and the raw ClickHouse table. Reporting-layer changes go to the `data-platform` folder of the monorepo, and a contract test catches drift. CDC uses an allowlist, not a denylist: each Debezium connector names the tables (table.include.list) and columns (column.include.list) it captures, so nothing else reaches Kafka or ClickHouse. Never captured: message bodies and attachments, organization statuses, MFA and session data, email addresses and display names (reporting uses stable hashed IDs). A contract test fails if a column outside the allowlist appears in a raw ClickHouse table.

## Data reconciliation

CDC failures are usually silent, so the reporting data in ClickHouse is checked against the service databases continuously and on a schedule, with a documented repair path.

| Check                                                                                                                                            | Frequency  | What it catches                                  |
|--------------------------------------------------------------------------------------------------------------------------------------------------|------------|--------------------------------------------------|
| Pipeline health: Debezium status and lag, replication-slot lag, Kafka consumer lag of the ClickHouse sink, DLQ counts                            | Continuous | Stopped or slow components                       |
| End-to-end freshness: each service writes a heartbeat row every 30 s (Debezium heartbeat); a check compares its timestamp in ClickHouse with now | Continuous | Stuck pipeline even when components look healthy |
| Counts and key totals per table and time bucket (e.g. posts by day and audience, reactions by day)                                               | Hourly     | Missing or duplicated data, most bugs            |
| Bucketed checksums: hash of `id + version` per key range on both sides, drill down to keys when a bucket differs                                 | Daily      | Individual missing, stale or undeleted rows      |

- **Watermark:** only rows last changed before now minus a safety margin are compared, so in-flight changes cause no false alarms. Deleted rows (`is_deleted`) and the source version are part of the comparison.

- **Comparison layer:** service tables are compared with ClickHouse's `raw_<service>` tables (using `FINAL` or `argMax` by version), not with the denormalized reporting views.

- **Ownership:** each service exposes an internal, authenticated reconciliation endpoint returning its own counts and bucket checksums (provided by `platform-starter-data`); nothing reads a service's database directly.

- **Checker:** a `reconciliation` Kubernetes CronJob in `data-platform` calls the endpoints, queries ClickHouse with a read-only user, and publishes results as Prometheus metrics with alerts on mismatch.

- **Repair:** Debezium incremental snapshots (via a signal table) re-read a table or key range while streaming continues; ReplacingMergeTree makes the replay idempotent. Steps live in a runbook referenced by the `app-cdc-change` skill.

- **Tests:** the end-to-end CDC tests in CI run a small reconciliation (write, wait for the watermark, assert matching checksums).

## Backups and restore

Backups are configured in every environment as part of a complete setup, even if they are rarely exercised. Targets for prod: RPO 5 minutes for service databases, RTO 1 hour; the test environment uses shorter retention.

| Component                       | Local (Compose)                                          | Kubernetes                                                                                                                      | AWS                                                                                                  | Retention (prod)                                                     |
|---------------------------------|----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
| PostgreSQL (services, Keycloak) | Nightly `pg_dump` container writing to `./.data/backups` | CloudNativePG `ScheduledBackup` + continuous WAL archiving to S3-compatible storage (SeaweedFS locally); point-in-time recovery | RDS automated backups with PITR, plus AWS Backup plan copying snapshots to a separate backup account | 35 days PITR, 12 monthly snapshots                                   |
| ClickHouse                      | Not backed up (rebuildable)                              | `clickhouse-backup` (or native `BACKUP … TO S3`) nightly                                                                        | Same on EKS, or ClickHouse Cloud backups                                                             | 14 days                                                              |
| Kafka                           | Not backed up                                            | Replication factor 3; topics, ACLs and connectors as Strimzi CRs in Git                                                         | MSK replication across 3 AZs; config in Terraform                                                    | Topic retention only                                                 |
| Debezium offsets and schemas    | —                                                        | Kafka internal topics; Apicurio storage backed up with its database                                                             | Same                                                                                                 | —                                                                    |
| Configuration and secrets       | Git                                                      | Git (GitOps); sealed-secrets key exported to a secure store                                                                     | Secrets Manager versioning; Terraform state in versioned S3                                          | Indefinite                                                           |
| Cluster resources and volumes   | —                                                        | Optional Velero for PVs and namespace resources                                                                                 | Velero to S3, or AWS Backup for EBS                                                                  | 14 days                                                              |
| OpenFGA database                | Nightly pg_dump                                          | CloudNativePG ScheduledBackup + WAL archiving                                                                                   | RDS automated backups with PITR                                                                      | 35 days                                                              |
| Object storage (media)          | Not backed up (demo media is reseeded)                   | SeaweedFS replication plus a nightly rclone copy to a second bucket                                                             | S3 versioning and replication to the backup account                                                  | 35 days of object versions; erased media is purged from versions too |

- **Encryption and isolation:** backups encrypted with KMS keys; prod backups in a separate AWS account with an AWS Backup Vault Lock, so a compromised workload account cannot delete them.

- **ClickHouse can always be rebuilt** from Postgres through Debezium incremental snapshots; backups only shorten recovery time.

- **Restore order:** restore a service database, then recreate its replication slot and run an incremental snapshot so CDC and ClickHouse catch up; raw tables deduplicate by version.

- **Runbook and drills:** a restore runbook per component in the `deploy` repo; a quarterly restore drill is defined (restore into a scratch namespace, run reconciliation against it) even if not yet scheduled.

- **Monitoring:** alert when the last successful backup or WAL archive is older than its expected interval.

## MCP servers

Two standalone Micronaut services built on Micronaut's MCP module (based on the MCP Java SDK), using HTTP transport at `/mcp` and the synchronous server mode on virtual threads. Source: [Micronaut MCP guide](https://micronaut-projects.github.io/micronaut-mcp/latest/guide).

|                     | app-mcp                                                          | reporting-mcp                                      |
|---------------------|------------------------------------------------------------------|----------------------------------------------------|
| Data access         | Application APIs only, via gateway and generated OpenAPI clients | ClickHouse `reporting` views only                  |
| Writes              | Allowed for narrow, idempotent tools behind `mcp:app:write`      | Never; enforced by ClickHouse                      |
| Auth scopes         | `mcp:app:read`, `mcp:app:write`                                  | `mcp:reporting:read`                               |
| Downstream identity | Keycloak token exchange (RFC 8693), no token passthrough         | Dedicated `mcp_reader` ClickHouse user             |
| Enforcement         | ArchUnit: no database driver on the classpath                    | `readonly=1` profile, grants, quotas, row policies |

**Common to both**

- OAuth 2.1 resource servers publishing Protected Resource Metadata (RFC 9728) with Keycloak as authorization server; clients use Auth Code + PKCE.

- Per-user rate limits, an audit log of each tool call (user, tool, argument hash, trace ID), response size caps and pagination.

**app-mcp tools.** Task-oriented, not one per endpoint (`list_my_groups`, `get_group_feed`, `create_post`, `search_posts`). Inputs are records with generated JSON Schema. Read tools carry `readOnlyHint`; mutating tools carry `destructiveHint`, take an idempotency key, and may require human confirmation.

**reporting-mcp read-only layers**

1.  ClickHouse user `mcp_reader`: `readonly=1` profile, `GRANT SELECT` only on `reporting.*`, no raw tables, no table functions (`url`, `file`, `remote`, `s3`).

2.  Profile limits: `max_execution_time`, `max_result_rows`, `max_rows_to_read`, `max_memory_usage`, concurrency quota.

3.  Row policies by tenant if multi-tenant, using the JWT claim.

4.  Application check: one `SELECT`/`WITH … SELECT` statement, parameterized values, results truncated with a flag.

Tools: `list_tables`, `describe_table`, `run_select`, `explain_query`, plus curated report tools (`top_posts_by_period`, `engagement_by_day`). A required negative-test suite proves ClickHouse rejects `INSERT`, `ALTER`, `SET readonly=0`, table functions, multiple statements and raw-table access. ClickHouse's official `mcp-clickhouse` (Python, read-only by default) is the fallback.

## Frontend

The SPA is React 19.3 with strict TypeScript, built with Vite and pnpm on the current Node 26 LTS, and authenticated through the BFF's session cookie, so it never handles tokens.

- React features: React Compiler on (no manual `useMemo`/`useCallback`), Actions with `useActionState` and `useOptimistic`, `use()` with Suspense, `useEffectEvent`, `<Activity>`, `<ViewTransition>`, Fragment refs, ref as a prop.

- Libraries: React Router (data mode) or TanStack Router, TanStack Query for server state, Zod, an API client generated from the services' OpenAPI specs.

- Framework-neutral code (generated API types, BFF auth and CSRF helpers) lives in a separate `web-common` package, so the UI framework can be replaced later.

- ESLint flat config with `eslint-plugin-react-hooks`, Prettier, accessibility baseline.

- Testing: Vitest + React Testing Library (query by role or label, `userEvent`), MSW for API mocking, Playwright E2E against the compose stack, axe checks.

## Runtime: Docker Compose and Kubernetes

The same stack runs in Docker Compose for daily work and on a local kind or k3d cluster, both persisting data under `./.data/` on the local machine.

**Docker Compose**

- Services: Keycloak (realm import), one Postgres with a database per service, ClickHouse, Kafka (KRaft), Kafka Connect (Debezium + ClickHouse sink), Apicurio, Valkey, OpenFGA, SeaweedFS, ClamAV, OpenSearch, Mailpit, every microservice, the Go media workers, bff, both MCP servers, web (nginx).

- Bind mounts to `./.data/{postgres,clickhouse,kafka,keycloak,seaweedfs,opensearch}` (gitignored), so data survives `docker compose down`.

- Init containers: connector registration, ClickHouse users, profiles and grants.

- Profiles `core`, `mcp`, `observability`; JVM images for daily work, a `compose.native.yml` override for pre-merge checks.

**Kubernetes**

- kind/k3d with `extraMounts` mapping `./.data` into the node; hostPath or local-path PersistentVolumes.

- Operators: CloudNativePG (one cluster per service), Strimzi (Kafka, `KafkaConnector`, `KafkaTopic`, `KafkaUser`), Altinity ClickHouse operator (`mcp_reader` declared in the spec), Keycloak operator, OpenFGA Helm chart (PostgreSQL store), SeaweedFS Helm chart, OpenSearch operator; Valkey, ClamAV, Mailpit and the Go media workers run as plain workloads.

- Kustomize `base/<service>` with overlays `local`, `aws-test`, `aws-prod`; Gateway API routes `/`, `/api`, `/mcp/app`, `/mcp/reporting`.

- Probes on Micronaut health endpoints, resource limits, HPA, sealed-secrets or External Secrets.

- NetworkPolicies: reporting-mcp reaches only ClickHouse, Keycloak and Valkey; app-mcp only the gateway, Keycloak and Valkey; each service its own database, Kafka, Keycloak, OpenFGA and Valkey, plus only what it declares: the services it calls (from its contracts), SeaweedFS and ClamAV for media-service and the media workers, OpenSearch for search-service. Policies are default-deny and generated from each service's declared dependencies, and the kind smoke test fails if a declared call is blocked. Every pod may also reach cluster DNS (port 53) and the OpenTelemetry collector, and the monitoring namespace may scrape metrics ports.

- Tilt or Skaffold for the dev loop.

## AWS deployment (planned, not yet tested)

AWS is a target overlay, not a different architecture: application code stays cloud-neutral, and only infrastructure-as-code and Kustomize overlays (`aws-test`, `aws-prod`) are AWS-specific. Testing on AWS may happen late or not at all.

**Current operating mode:** for now the main running environment is local (Docker Compose in WSL2, kind for Kubernetes testing). The AWS setup below is the full target; what actually runs on AWS follows the free-tier operating mode in the [DevOps Plan](https://claude.ai/artifact/UX1kgU6VfGGg1rKrYZarZj): an on-demand test environment on a single instance, created only when needed, and prod kept as code until a budget is set aside.

| Concern          | Local                                      | AWS                                                                                                                                             |
|------------------|--------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Kubernetes       | kind / k3d                                 | EKS with Karpenter; Graviton (arm64) nodes where possible                                                                                       |
| Ingress          | Envoy Gateway (Gateway API)                | Envoy Gateway behind an ALB (see Load balancing), same Gateway API config                                                                       |
| PostgreSQL       | CloudNativePG                              | Amazon RDS for PostgreSQL with `rds.logical_replication=1`; separate instances per service in aws-prod (aws-test runs CloudNativePG in-cluster) |
| Kafka            | Strimzi                                    | Amazon MSK with IAM auth; Kafka Connect (Debezium, ClickHouse sink) stays on EKS via Strimzi                                                    |
| Schema registry  | Apicurio                                   | Apicurio on EKS                                                                                                                                 |
| ClickHouse       | Altinity operator                          | ClickHouse Cloud on AWS over PrivateLink, or Altinity operator on EKS with gp3 volumes                                                          |
| Keycloak         | Keycloak operator                          | Keycloak operator on EKS, database on RDS                                                                                                       |
| Secrets          | sealed-secrets                             | AWS Secrets Manager + External Secrets Operator; EKS Pod Identity for IAM                                                                       |
| Images           | GHCR                                       | GHCR, mirrored to ECR for in-VPC pulls                                                                                                          |
| Persistence      | `./.data` hostPath                         | EBS CSI (gp3) volumes and managed-service storage                                                                                               |
| Observability    | Prometheus, Grafana                        | Same self-hosted Grafana stack (Prometheus or Mimir, Loki, Tempo) on EKS with S3 storage                                                        |
| Cache            | Valkey                                     | Amazon ElastiCache for Valkey                                                                                                                   |
| Authorization    | OpenFGA (Helm chart, PostgreSQL store)     | OpenFGA on EKS, store on RDS                                                                                                                    |
| Media storage    | SeaweedFS (S3 API)                         | S3 with CloudFront for signed media links                                                                                                       |
| Search           | OpenSearch operator (single node locally)  | OpenSearch operator on EKS, or Amazon OpenSearch Service                                                                                        |
| Media processing | Go media workers and ClamAV as Deployments | Same on EKS, Graviton nodes                                                                                                                     |
| Mail             | Mailpit                                    | Mailpit until email sending arrives in a later phase                                                                                            |

- **Accounts and network:** AWS Organizations with separate test and prod accounts, all in one EU region (default eu-north-1, Stockholm); a VPC across three AZs, private subnets for nodes and data, VPC endpoints for ECR, S3, STS and Secrets Manager.

- **Infrastructure as code:** Terraform or OpenTofu in a new `infra-aws` repo; GitHub Actions assume AWS roles through OIDC, with no stored keys.

- **Deploy:** Argo CD on EKS syncs the `aws-*` overlays from the `deploy` repo.

- **Native images on arm64:** native images cannot be cross-compiled, so build amd64 and arm64 images on matching GitHub runners and publish a multi-arch manifest.

- **CDC on managed Postgres:** confirm replication-slot behaviour on RDS failover and set slot WAL limits before relying on CDC in prod.

- **Cost:** aws-test runs every data service in-cluster (as locally) to avoid managed-service baseline costs.

- **Delivery:** aws-test arrives in phase 7 of [Implementation phases](https://claude.ai/artifact/NWk7UV4YhP9nVa3eP5xp6S), as one EC2 instance with k3s created from `infra-aws`; aws-prod (EKS and managed services, as in this table) stays defined as code only.

## Load balancing, high availability and shared cache

In AWS every tier runs as multiple instances behind a load balancer, the service databases run as a primary plus a standby replica, and service instances share a Valkey cache.

| Tier                       | AWS setup                                                                                                                                                  | Local / kind equivalent                            |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------|
| Frontend                   | React build on S3 behind CloudFront (TLS via ACM, caching at the edge); `/api` and `/mcp` paths routed to the load balancer                                | nginx container                                    |
| Load balancer              | Application Load Balancer via the AWS Load Balancer Controller, with AWS WAF; it forwards to Envoy Gateway, so routing rules stay in Gateway API resources | Envoy Gateway only                                 |
| Services, BFF, MCP servers | At least 2 replicas each, spread across AZs (topology spread constraints, PodDisruptionBudgets), HPA scaling                                               | 1 replica, 2 for failover tests                    |
| PostgreSQL                 | RDS Multi-AZ: a primary plus a standby in another AZ with automatic failover; an optional read replica for read-heavy service endpoints                    | CloudNativePG with 2 instances (primary + replica) |
| Shared cache               | Amazon ElastiCache for Valkey, cluster mode with a replica per shard, TLS and auth                                                                         | Valkey container                                   |

**Shared cache usage (Valkey)**

- BFF sessions (Micronaut session store on Redis protocol), so any BFF instance can serve any user and instances can be replaced freely.

- Shared rate-limit counters and idempotency keys for the MCP servers and APIs.

- Read-through caching of slow-changing data (reference data, group and profile lookups) via `micronaut-cache` with the Redis/Lettuce module; short TTLs, and entries evicted by domain events from Kafka so all instances stay consistent.

- The cache is never the source of truth; services work, more slowly, if Valkey is unavailable.

**Consequences for the design**

- All services stay stateless; no in-memory sessions or local caches that must agree across instances.

- MCP servers run in stateless HTTP mode (or with session affinity on the load balancer) so any instance can answer a request.

- CDC follows the primary: Debezium reconnects after an RDS failover, and replication-slot behaviour on failover is tested in the AWS test environment (see the AWS section).

- Valkey is BSD-licensed and Redis-protocol compatible; Valkey is added to Compose, Kubernetes manifests, NetworkPolicies and the `data` skill plugin.

## EU region and personal data removal

All AWS resources run in one EU region (default `eu-north-1`, Stockholm), and personal data can be removed on request from every place it is copied to: service databases, Kafka, ClickHouse, caches, logs and backups.

- **Region:** EKS, RDS, MSK, ClickHouse, ElastiCache, S3, logs and backups stay in the EU; the backup account copies within the EU (e.g. `eu-central-1`). An AWS Organizations policy blocks non-EU regions.

- **Minimize copies:** domain events carry IDs, not personal data, where possible; ClickHouse reporting views exclude or pseudonymize personal fields (stable hashed IDs instead of names and emails); logs and traces contain no personal data (enforced by a log-masking filter in `platform-starter-core`).

- **Erasure workflow:** `account-service` owns it. A user's own account deletion (after the 14-day grace period) or an admin request publishes `subject-erasure-requested` on Kafka. Each service deletes or anonymizes that person's data and answers with `subject-erased`; the request is complete when every registered service has answered, with an alert well before the one-month GDPR deadline.

- **Propagation:** CDC carries the deletes to ClickHouse, where `raw_*` tables are physically purged (lightweight `DELETE` or `OPTIMIZE … FINAL` with `is_deleted`); CDC topics use short retention (7 days); Valkey keys for the person are evicted; Keycloak deletes the user account.

- **Backups:** backups expire within their retention (35 days). A ledger of erased subject IDs (no personal data) is kept, and the restore runbook re-applies all erasures after any restore.

- **Reconciliation** includes a check that erased subjects no longer appear in ClickHouse.

## Conventions

These conventions apply to every service, event, API and UI screen.

| Topic        | Convention                                                                                                                                                                                                                                                                                             |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| IDs          | UUIDv7 everywhere (time-ordered, index-friendly, usable as pagination cursors), generated in the application; Postgres `uuid` columns                                                                                                                                                                  |
| Time         | Instants stored in UTC (`timestamptz`, Java `Instant`); APIs and events use ISO 8601 with offset (`2026-11-16T05:46:00Z`); where local time matters (e.g. a scheduled appointment) the IANA time zone is stored too; the UI shows local time with `Intl.DateTimeFormat` in the user's time zone        |
| Pagination   | Cursor (keyset) pagination on all list APIs: `?limit=50&after=<cursor>` returns items plus `nextCursor`; the UI loads the next page as the user scrolls (TanStack Query `useInfiniteQuery`, an IntersectionObserver trigger, TanStack Virtual for long lists); large reports use async exports instead |
| UI languages | English, Finnish and Swedish                                                                                                                                                                                                                                                                           |

**Internationalization**

- Frontend: react-i18next (or FormatJS) with ICU message format and one file per locale (`en`, `fi`, `sv`) in `web-common`; the language comes from the user profile, falling back to the browser setting; dates, numbers and currencies through the `Intl` APIs.

- APIs return error codes in `ProblemDetail`; the UI translates them, so the backend does not return user-facing text.

- Backend-generated text (emails, exports, notifications) uses Micronaut `MessageSource` bundles in the same three languages.

- User-entered content that must exist in several languages is stored as a per-locale map (e.g. `{"en": …, "fi": …, "sv": …}`).

- Sorting and search use locale-aware collation (Postgres ICU collations such as `fi-FI-x-icu`) so å, ä and ö sort correctly.

- Keycloak login and account pages use a theme with all three languages.

**Rolling deployments.** Because at least two instances run during every rollout, schema changes follow expand-then-contract, APIs and events keep the previous version until all consumers move, and scheduled jobs run as Kubernetes CronJobs or behind a distributed lock.

**Decided during app planning:** authorization uses OpenFGA relationships, and organizations and groups are spaces in `space-service` (see the Application plan). Cross-service workflows are choreographed with events through the outbox, with no saga orchestrator; each long-running workflow, such as erasure, account deletion or media processing, keeps its state in the service that owns it. Service-to-service calls carry the caller's identity: a service exchanges the incoming token for one scoped to the target service (Keycloak token exchange), background jobs use client-credentials tokens, and there is no mTLS mesh in phase one. **Added alongside the app layer:** observability backends and SLOs, load and security testing, data retention, multi-repo local development and AWS cost controls; canary releases come later and there are no feature flags. Cross-region disaster recovery is out of scope.

## GitHub repositories and Actions

Code lives in public repositories under a personal GitHub account, in a hybrid layout: one monorepo per implementation holds its platform libraries and all its services, and a few shared repos hold what both implementations use. Each service still has its own image, version, CI path and deployment.

| Repo                                       | Contents                                                                                                                                                                                                                                            |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `micronaut-platform` (this implementation) | Monorepo: `platform/` (Maven parents, BOM, starters, test libs), `services/<name>/` for all 12 services (code, migrations, Debezium config, raw ClickHouse tables), `data-platform/` (ClickHouse reporting layer, users, grants), service generator |
| `spring-platform` (other implementation)   | Same structure for the Spring Boot services                                                                                                                                                                                                         |
| `frontend`                                 | React app and `web-common` (shared)                                                                                                                                                                                                                 |
| `media-workers`                            | Go media processing workers (shared)                                                                                                                                                                                                                |
| `contracts`                                | OpenAPI and AsyncAPI specs, OpenFGA model; generated Java clients and TS types (shared)                                                                                                                                                             |
| `deploy`                                   | Compose files, Kustomize, operator CRs, Keycloak realm, one folder per implementation (GitOps source)                                                                                                                                               |
| `infra-aws`                                | Terraform / OpenTofu (shared)                                                                                                                                                                                                                       |
| `ai-skills`                                | Claude Code plugin marketplace (shared)                                                                                                                                                                                                             |
| `.github`                                  | Reusable workflows, templates, project landing page                                                                                                                                                                                                 |

- CI in the monorepo builds and deploys only the services a change touches (path filters plus the Maven reactor); each service is tagged and released separately with release-please in monorepo mode.

- Repos carry topics only (custom properties are organization-only); a GitHub Project board tracks work across all repos.

- New services are created with a generator task inside the monorepo instead of a template repo.

<!-- -->

- End-to-end and performance tests for both implementations live in a separate shared `system-tests` repo (see the [DevOps Plan](https://claude.ai/artifact/UX1kgU6VfGGg1rKrYZarZj)).

**Reusable workflows**

- `maven-ci.yml`: build, unit tests, Testcontainers integration tests, ArchUnit, coverage gate, skill-override lint.

- `native-build.yml`: `graalvm/setup-graalvm`, native tests and image on a 16 GB runner, built in the java-native template's Debian 13 stage and smoke-tested as the runtime container; on main, labeled PRs and nightly.

- `frontend-ci.yml`: pnpm, lint, type-check, Vitest, Playwright.

- `container-publish.yml`: multi-arch images to GHCR, Trivy scan, cosign signing, SBOM attestation.

- `release.yml`: release-please from Conventional Commits; `platform` also publishes to GitHub Packages.

- `deploy` repo: PR workflow spins up kind (`helm/kind-action`) and runs an end-to-end smoke test; on merge, Argo CD syncs (GitOps). Service CI opens the image-tag bump PR.

**Security and governance**

- CodeQL (Java, TypeScript), secret scanning with push protection, dependency-review action, OIDC federation for cloud deploys.

- Repository rulesets applied by script (required checks, signed commits, linear history, pull request required, no approval while the project has one developer), CODEOWNERS, Renovate for Maven, npm, Actions, Docker and the platform version.

- GitHub Packages needs authentication even to read Maven packages: developers use a PAT in `~/.m2/settings.xml`, CI uses `GITHUB_TOKEN` with `packages: read`.

- Optional: the Claude Code GitHub Action for PR review using the same skill plugins.

## AI skills

Skills are layered by composition: generic coding, then language, then framework or technology, then application. Backend and frontend frameworks are separate plugins, so either can be replaced without touching the rest.

| Layer                  | Plugin       | Skills                                                                                                                                                                                                                                                                                                        | Mentions the app? |
|------------------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| 1\. Base               | `core`       | coding-standards, secure-coding, testing-principles, git-workflow, api-design, event-design, mcp-design                                                                                                                                                                                                       | No                |
| 2\. Language           | `java`       | java25, junit6, graalvm-native, maven-build                                                                                                                                                                                                                                                                   | No                |
| 2\. Language           | `typescript` | typescript, node-lts, web-testing (Vitest, MSW, Playwright, axe), vite; the plugin runs TypeScript 7's own language server                                                                                                                                                                                    | No                |
| 2\. Language           | `go`         | go (idioms, errors, context and cancellation, goroutines and bounded concurrency), go-testing (table-driven tests, the race detector, integration tests with containers), go-modules (module layout, pinned dependencies, golangci-lint, govulncheck, static CGO-free builds for the distroless static image) | No                |
| 3\. Backend framework  | `micronaut`  | micronaut5, micronaut-test, micronaut-data, micronaut-kafka, micronaut-security, micronaut-mcp, micronaut-native                                                                                                                                                                                              | No                |
| 3\. Frontend framework | `react`      | react19, react-testing-library, react-data, react-forms                                                                                                                                                                                                                                                       | No                |
| 3\. Technology         | `data`       | postgres-flyway, clickhouse, debezium-cdc, kafka-ops                                                                                                                                                                                                                                                          | No                |
| 3\. Technology         | `infra`      | docker, k8s-operators, github-actions                                                                                                                                                                                                                                                                         | No                |
| 4\. Application        | `app`        | app-architecture (framework-neutral), app-cdc-change, app-local-env, app-new-service, app-backend-binding, app-frontend-binding, app-go-worker (each Go worker's --healthcheck argument and the Kafka and Pulsar adapters)                                                                                    | Yes               |

**Conventions**

- Concepts sit low, framework code high: Kafka idempotency, MCP tool design and test philosophy live in `core`; `@KafkaListener`, `@Tool` and React hooks live in the framework plugins.

- Each `SKILL.md` opens with a "Builds on" line naming lower skills; references point only down or sideways, and framework plugins never reference each other.

- Unique skill names everywhere; plugin skills are namespaced (`java:java25`). Overrides are stated explicitly, never done by name shadowing.

- Narrow descriptions so the right skill triggers; short `SKILL.md` files with details in reference files.

- New frameworks (e.g. Quarkus, Vue) are added beside existing plugins; each repo enables only what it uses.

**Distribution.** The `ai-skills` repo is a Claude Code plugin marketplace. Each repo commits `.claude/settings.json` with `extraKnownMarketplaces` and `enabledPlugins`: backend repos enable `core`, `java`, `micronaut`, `data`, `app`; the frontend enables `core`, `typescript`, `react`, `app`; `media-workers` enables `core`, `go`, `review`. The `go` plugin is written at the start of phase 3, with the first media worker. Service-specific domain skills live in each repo's `.claude/skills/`, and each repo's `CLAUDE.md` lists its skill stack and non-negotiables. CI in `ai-skills` validates frontmatter, resolves "Builds on" references, and fails if a framework-neutral skill names a framework.

**Service overrides**

- A service may override a shared rule with a uniquely named local skill (e.g. `post-service-overrides`) that names the exact shared skill and rule, the replacement, the scope and the reason.

- Overrides are also listed in the repo's `AGENTS.md`, the tool-neutral instructions any coding agent reads, and each links an ADR. `CLAUDE.md` imports `AGENTS.md`, so Claude Code always has them loaded, and adds only the Claude-specific parts (skills plugins, subagents).

- Whole-stack differences disable a plugin and enable another in `.claude/settings.json`.

- CI lints overrides; recurring overrides are promoted into the shared skill.

- Non-negotiables cannot be overridden and are enforced in code: Java and Maven only, database per service, app-mcp never touches a database, reporting-mcp is read-only at the database level, migrations in lockstep, tests required, no preview features, every service passes the native build.

## Phased delivery and risks

Delivery follows [Implementation phases](https://claude.ai/artifact/NWk7UV4YhP9nVa3eP5xp6S): phase 0 sets up the tooling and a minimal platform parent, and phases 1–8 build this implementation, each ending with working, tested software; native builds and skills exist from phase 0.

| Risk                                                                       | Mitigation                                                                            |
|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Replication-slot WAL growth when Connect is down                           | Monitor slots, set `max_slot_wal_keep_size`, alert                                    |
| Reports are eventually consistent                                          | Agree acceptable lag with users; show data freshness in the UI                        |
| Native incompatibility in third-party libraries (ClickHouse JDBC, MCP SDK) | Phase 1 spike, committed metadata, JVM fallback image                                 |
| Slow, memory-hungry native builds                                          | 16 GB runners, Maven cache, native on main/labeled PRs/nightly                        |
| Keycloak token-exchange setup                                              | Prototype early in phase 6                                                            |
| Agents steered by text in data they read                                   | Narrow, idempotent write tools, write scope, human confirmation for destructive tools |
| Platform version drift across repos                                        | Renovate, policy to stay within one minor version                                     |
| Slower cross-repo changes than a monorepo                                  | Clear ownership: schema changes stay in one service repo                              |
| One Postgres cluster per service adds operations load                      | One shared instance with separate databases locally                                   |
| GraalVM distribution affects GC and licensing                              | Decide in phase 1                                                                     |
