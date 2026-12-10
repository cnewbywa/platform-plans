# Implementation phases

Nov 28, 2026 · [@cnewbywa](https://github.com/cnewbywa)

The work splits into ten phases. Phase 0 sets up repositories and tooling. Phases 1–8 build the Micronaut implementation one vertical slice at a time, until it is complete, deployed and hardened. Phase 9 rebuilds the same 12 services on Spring Boot, reusing the frontend, Go media workers, contracts and system tests. Phase-two features come after both.

This doc orders the work only. What each part is lives in the [Application plan](https://claude.ai/artifact/FdximbiyBDdtKn6oUr5MK8), the [Micronaut architecture plan](https://claude.ai/artifact/CtZ2Kiu5zQswVo5g6uXgQL), the [Spring Boot plan](https://claude.ai/artifact/GpUNRKdtySP5cmKc8e2g71) and the [DevOps plan](https://claude.ai/artifact/UX1kgU6VfGGg1rKrYZarZj). Phases have no calendar dates; each ends at its exit criterion, not on a deadline.

![implementation roadmap · 10 phases, 1 gate](images/implementation-phases/media/image1.png)

implementation roadmap · 10 phases, 1 gate

The diamond is the gate: the Micronaut implementation is tagged and released before any Spring Boot code is written.

## Sequencing rules

Every phase ends with something that runs locally with `task up`, passes CI and can be shown in the browser.

- **Vertical slices.** A feature lands with its migration, API, events, UI, unit and integration tests and at least one Playwright scenario in `system-tests`. Nothing is "backend now, UI later".

- **Micronaut first, then Spring.** One implementation is finished before the other starts, so the second one is a like-for-like rebuild against fixed contracts and tests rather than two moving targets.

- **Shared parts built once.** The frontend, Go media workers, `contracts`, `system-tests`, `deploy` templates and `ai-skills` are written during phases 0–8 and must stay implementation-neutral, so phase 9 changes no shared code.

- **Risky things spiked early.** Native-image compatibility, OpenFGA, token exchange and (for Spring) the Pulsar-to-Pinot pipeline each get a spike in the phase before they are needed.

- **Infrastructure arrives when a feature needs it.** Valkey comes with sessions, SeaweedFS with media, OpenSearch with search, Debezium and ClickHouse with reporting, so the local stack grows one service at a time and stays inside the 24 GB WSL2 budget.

- **Free tier holds throughout.** aws-test is used on demand from phase 7; aws-prod stays code only.

## Phases

### Phase 0 — Groundwork

An empty service template builds, tests and publishes from CI before any feature code exists.

- The 10 public repos under the personal GitHub account, Apache 2.0 licence, READMEs that open by calling this a technology test project, a placeholder codename kept in one config value, repository rulesets applied by script (pull request and checks required, signed commits, no approval while solo), CODEOWNERS, Renovate.

- `.github` reusable workflows, Taskfile commands, lefthook hooks, SonarQube Cloud quality gate, CodeQL, dependency review.

- `task setup`: on WSL, `.wslconfig` (memory set to 75% of the machine's RAM), kernel settings, checks for the preinstalled Java 25, Node 26, Go 1.27 and Docker (Docker Desktop or Docker Engine in WSL2), SSH key and gh login; installs Liberica NIK 25, pnpm, Task, lefthook, kind, Tilt, gcc and the zlib headers, jq, shellcheck, gitleaks, actionlint, unzip, curl, and checks that gh can register signing keys (if not, it reports it with a pointer to GitHub's install instructions, skips signing and cloning, and still runs the other checks); required tools are only reported if missing, pinned tools are installed at the script's versions, and a package that fails to install does not stop the rest (details in the DevOps plan). It checks tools and versions, not the distro; the reference setup on both machines is Ubuntu 26.04 LTS on WSL 3.0. The laptop uses the low-memory mode, `task dev -- <service> --stubs`, which works from phase 1.

- A minimal Micronaut platform parent and BOM (Java 25, build plugins, native profile, quality checks) and the service template built on it, so the hello-world service can build a native image; the starters come in phase 1.

- Shared Dockerfile templates (java-jvm, java-native, go, nginx) in the .github repo, since the shared repos use them too, and publishing to ghcr.io, GitHub Packages Maven and npm.

- `ai-skills` marketplace with layers 1 and 2 (core, java, typescript); `task review` with the reviewer subagents. AI tools are optional: Claude Code is installed only with task setup -- --with-claude, task review exits cleanly without it, and each repo's AGENTS.md holds the tool-neutral instructions.

- `contracts` repo skeleton (OpenAPI, AsyncAPI, Avro) and `system-tests` repo with Playwright and k6 wired up.

**Done when:** a hello-world service from the template passes the PR checks, builds a native image and is pulled from ghcr.io by `task up`.

### Phase 1 — Walking skeleton

A user signs up, signs in with MFA through the BFF and sees their own profile.

- Micronaut `platform` starters `platform-starter-core`, `platform-starter-security`, `platform-starter-data` and `platform-test` on top of the phase 0 parent; first release. There is no separate web starter: core carries those defaults (Problem Details, health). `platform-starter-security` is separate, so that only services that validate tokens get it. `platform-starter-kafka` comes when Kafka arrives, and `platform-starter-mcp` with the MCP servers.

- Compose stack: PostgreSQL and Valkey, plus the shared identity platform's Compose file (Keycloak, Mailpit) from the new `identity` repo, which every app uses.

- account-service (profile, settings, UUIDv7, UTC with offset), bff-service (session cookie in Valkey, token exchange), Keycloak realm with TOTP, WebAuthn and recovery codes. An application admin role exists from the start; until the admin area arrives in phase 4, MFA resets go through the Keycloak admin console, whose admin events are the audit trail.

- Frontend shell: React 19.3, TanStack Router and Query, i18n for EN/FI/SV, sign-in, profile page, accessibility checks in CI.

- Native-image spike on the risky libraries (ClickHouse JDBC, MCP SDK, OpenFGA client, Kafka client).

**Done when:** sign-up → MFA → profile runs as a Playwright scenario against native images.

### Phase 2 — Spaces, posts and feeds

The core product works: people post in their profile, groups and organizations, and read feeds.

- space-service: users' spaces, groups, organizations, memberships, invites that must be accepted, roles. Only the application admin creates organizations, through an admin-only endpoint called with task org:create until the admin area arrives in phase 4.

- OpenFGA for ReBAC, added to the shared identity platform with a store per app; each service writes its relationships through the outbox and the shared library.

- Kafka (KRaft), transactional outbox, Apicurio, first inter-service events and contract tests.

- post-service: 256-character posts, replies, reactions, pins (3 personal, 5 per group), tags, edit history, 30-day deletion placeholder.

- Feeds: All and Followed tabs, cursor pagination with infinite scroll; follows and private accounts.

- Demo-data seed job.

**Done when:** the visibility rules for all 7 audiences pass as system tests, including the negative cases.

### Phase 3 — Media, messages and presence

Posts carry images and short videos, and people talk in direct messages.

- First: the `go` skills plugin in `ai-skills` (layer 2: go, go-testing, go-modules), so the media workers are written with it; `media-workers` enables `core`, `go`, `app-shared` (with `app-go-worker`), `review`.

<!-- -->

- media-service with SeaweedFS (S3 API; MinIO's open-source edition was archived in February 2026), after a short spike that checks the S3 features media, backups, the Pinot deep store and Pulsar offload need; ClamAV and the Go workers (image resizing, video up to 2 minutes), whose messaging interface gets both a Kafka and a Pulsar adapter now, each tested against its broker; `media-uploaded` / `media-ready` / `media-failed` events.

- messaging-service: 1:1 and group conversations, read receipts, typing indicators over the BFF's real-time channel.

- Presence (online, away, offline, manual) and voluntary organization statuses, in Valkey.

- notification-service, in-app only; email stays captured by Mailpit.

**Done when:** a post with 10 attachments and a group conversation work end to end, and an infected test file is rejected.

### Phase 4 — Search, safety and self-service

The app is safe to open to strangers.

- search-service with OpenSearch: posts, people, groups, tags.

- moderation-service: reports on posts, replies, users and direct messages (the reported message plus up to 5 earlier ones), blocking, moderator queue.

- Abuse protection: rate limits in Valkey, upload limits. Application admin area: moderation queue, creating organizations, suspending and reinstating users, MFA reset, and the audit log of every admin action.

- Account self-service: organizations enforcing MFA, data export, account deletion through the GDPR erasure workflow.

**Done when:** an erasure request removes the person from every store the platform has at this point, and a reconciliation check proves it.

### Phase 5 — Reporting and analytics

CDC feeds the reporting database and users see their analytics page.

- Debezium per service database into Kafka with table and column allowlists (no message text, organization statuses or personal fields), ClickHouse sink, layered schema (raw → materialized views → reporting).

- reporting-service and the analytics page: top 10 liked and viewed posts for users and group admins, all time / 30 days / 10 days / custom.

- Data verification: pipeline health, freshness heartbeat, reconciliation CronJob; backups for PostgreSQL and ClickHouse.

**Done when:** a new post appears in the analytics page within the freshness target and reconciliation reports no drift.

### Phase 6 — MCP servers

Agents can use the app and query reporting safely.

- reporting-mcp: `mcp_reader` user, read-only profile, tools, the negative-test suite.

- app-mcp: token-exchange prototype first, then read tools, then write tools behind `mcp:app:write`.

- Implementation-neutral MCP tests in `system-tests` so phase 9 reuses them. Shared tests call only the app-mcp tools and the curated reporting tools (top_posts_by_period, engagement_by_day); free-form run_select tests stay in each implementation, because ClickHouse and Pinot SQL differ.

**Done when:** Claude Code, connected to both servers, lists a user's groups, posts on their behalf and cannot write to ClickHouse.

### Phase 7 — Kubernetes and delivery

The same stack runs on Kubernetes locally and on aws-test, deployed by GitOps.

- kind with operators (CloudNativePG, Strimzi, Altinity, Keycloak), Kustomize overlays, persistence, NetworkPolicies, Tilt.

- Argo CD, migrations as sync-hook Jobs, Kyverno policies, the self-hosted Grafana stack.

- `infra-aws`: aws-test as one EC2 instance with k3s, `task aws:up` / `aws:down` with the 4-hour TTL; aws-prod defined as code only. On aws-test, Keycloak self-registration stays off until email sending exists, and Mailpit is reachable only by port-forward. task aws:up generates fresh demo passwords and MFA secrets for each environment and hands them to the seed job and the smoke suite, which skips the register-and-verify flow there.

**Done when:** a merged PR reaches aws-test through Argo CD and the smoke suite passes there.

### Phase 8 — Hardening and Micronaut release

The Micronaut implementation is complete and measured.

- Tracing across HTTP and Kafka, dashboards and alerts.

- Full Playwright suite, k6 load tests comparing JVM and native, PGO evaluation.

- MCP and security review; accessibility audit; tuning of the AI review agents.

**Done when:** the full system-test suite is green and a tagged release of the Micronaut implementation exists with published performance numbers.

### Phase 9 — Spring Boot implementation

The same app, rebuilt on Spring Boot, passes the same system tests unchanged.

- Spike first: Pulsar 5.0 → Pulsar Functions → Pinot upsert tables, and Debezium MongoDB from the separate IO connector repo.

- `spring-platform` with Gradle Kotlin DSL convention plugins and starters; Percona Operator for MongoDB with PBM.

- The 12 services in the phase 1–6 order, each slice done when its Playwright scenarios pass against Spring; MCP servers with Spring AI.

- Kubernetes overlays and Argo CD apps for the Spring stack.

- A comparison write-up: build times, image sizes, startup, memory, throughput, developer experience.

**Done when:** `system-tests` passes unchanged against both implementations and the comparison is published.

## Later

These are agreed but come after phase 9, in no fixed order.

- **assistant-service:** the local helper (Python option, about 3B model) as an MCP client of app-mcp.

- **Organizations:** posting as an organization, organization analytics.

- **Feeds:** the For you tab.

- **Email:** sending notification email and email alerts (Mailpit until then).

- **Delivery:** canary releases; a real aws-prod deployment if credits allow.

Still open in the Application plan: the working title, needed by phase 1. Registration is decided: personal accounts register themselves, and organizations are invite-only.
