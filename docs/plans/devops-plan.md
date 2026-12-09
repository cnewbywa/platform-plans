# DevOps Plan: Build, Quality, Delivery and Local Automation

Nov 23, 2026 · [@cnewbywa](https://github.com/cnewbywa)

## Principles

This plan covers how both implementations (Micronaut and Spring Boot) and the shared repos are built, checked, delivered and run; the architecture plans and the application plan link here for DevOps.

- **Automate everything, locally too.** One setup command, one command to start the stack, one command for reviews; no manual steps in any runbook that a script could do.

- **Build once, run everywhere.** CI builds each image once; the same signed image runs locally, in the AWS test environment and in prod.

- **Same pattern for every service.** Shared Dockerfile templates, reusable workflows and task includes, so adding a service needs no new pipeline work.

- **Public by default.** Repositories and packages are public; nothing secret ever enters a repository.

- **Quality gates block, AI advises.** Tests and the SonarQube Cloud quality gate decide whether code can merge; AI reviews add comments a human decides on.

- **Easy to use or it will not be used.** Every tool is one short command with sensible defaults.

- **AI tools are optional.** Nothing in the app, the build, the tests or merging needs an AI tool. Claude Code is installed only on request (`task setup -- --with-claude`), `task review` exits cleanly without it, and the AI review on pull requests runs in CI and only comments. Each repo's shared instructions for AI tools live in `AGENTS.md`, which other coding agents also read; `CLAUDE.md` points to it and adds the Claude-only parts (skills plugins, subagents).

## Delivery flow

Every change follows the same path from the laptop to production, with automated gates at each step and AI review as an optional or advisory step (dashed).

![delivery flow · local, pull request, delivery](images/devops-plan/media/image1.png)

delivery flow · local, pull request, delivery

Only the required checks block; images are built once after merge and the same digests move from the test environment to prod.

## Repositories and GitHub account

All code lives in ten public repositories under a personal GitHub account: one monorepo per implementation and eight shared repos.

| Repo                 | Contents                                                                                                                                                                                                                                        |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `micronaut-platform` | Monorepo: `platform/` (Maven parents, BOM, starters), `services/<name>/` for all 12 services, `data-platform/` (ClickHouse reporting layer), service generator                                                                                  |
| `spring-platform`    | Monorepo: `build-logic/` (Gradle convention plugins, catalog), `platform/` (starters), `services/<name>/` for all 12 services, `data-platform/` (Pinot, Pulsar policies), service generator                                                     |
| `frontend`           | React app and `web-common`, with component tests                                                                                                                                                                                                |
| `media-workers`      | Go media processing workers                                                                                                                                                                                                                     |
| `contracts`          | OpenAPI and AsyncAPI specs, OpenFGA model, generated clients and types                                                                                                                                                                          |
| `system-tests`       | End-to-end tests (Playwright), performance tests (k6), production checks; run against either implementation                                                                                                                                     |
| `deploy`             | Compose files, Kustomize, operator CRs; one folder per implementation                                                                                                                                                                           |
| `identity`           | Shared identity platform for every app: Keycloak realm, themes and extensions (plain Java), OpenFGA server, Mailpit; its Compose file, which `task up` and `task dev` start first, Kustomize, and backups of the Keycloak and OpenFGA databases |
| `infra-aws`          | Terraform / OpenTofu                                                                                                                                                                                                                            |
| `ai-skills`          | Claude Code plugin marketplace (skills, review agents)                                                                                                                                                                                          |
| `.github`            | Reusable workflows, issue and PR templates, the project landing page, the ruleset script                                                                                                                                                        |

- **Finding things:** the README of `.github` is the landing page, states that this is a technology test project, and links both implementations; it and the main repos are pinned on the account profile. The plans themselves are mirrored read-only into a separate platform-plans repo (docs/plans/), pushed from claude.ai whenever they change.

- **Grouping:** topics (`micronaut`, `spring-boot`, `shared`, `go`) and nothing else: custom properties exist only for organizations, so the ruleset script targets repos by an explicit list.

- **Planning:** one GitHub Project board collects issues and PRs from all repos, with board, table and roadmap views by phase.

- **Inside a monorepo:** each service has its own folder, tests, Dockerfile, image, version and CODEOWNERS entry; CI builds only what a change touches.

- **Licence:** Apache 2.0 in every repo, plus `SECURITY.md` and private vulnerability reporting.

## Local environment: Windows + WSL2

Development runs in Linux; the plans require tools and versions, not an operating system or distro. The reference setup, used on both the main 32 GB Windows machine and the laptop, is Ubuntu 26.04 LTS on WSL 3.0 (distros run as WSL 2 VMs, so .wslconfig applies). task setup checks the tools and their versions rather than the distro; it installs system packages with whichever of apt, dnf, yum, zypper or pacman it finds, and skips the WSL-specific steps (.wslconfig, kernel settings) outside WSL. Alpine (musl) is not supported. It runs on x86-64 and arm64; one implementation's full stack needs about 14–20 GB, so WSL2 gets more memory than its default and only one implementation runs at a time.

**Windows: `%UserProfile%\.wslconfig`**

    [wsl2]
    memory=24GB
    swap=8GB
    networkingMode=mirrored

    [experimental]
    autoMemoryReclaim=gradual

**Ubuntu: `/etc/wsl.conf` and kernel settings**

    [boot]
    systemd=true

    # /etc/sysctl.d/99-dev.conf
    # sysctl.d files allow comments only on their own lines
    # required by OpenSearch
    vm.max_map_count=262144
    # Vite, Tilt and IDE file watchers
    fs.inotify.max_user_watches=524288

- **Docker Desktop with the WSL2 backend**: installed on the Windows host (Docker 29.9) with Ubuntu integration on; its engine runs in the same WSL2 VM, so the .wslconfig memory limit covers it. Docker Engine inside Ubuntu is the fallback.

- **Everything on the Linux filesystem:** repos and `./.data` under `~/`, never under `/mnt/c`; IntelliJ and VS Code run in WSL mode.

- **Hostnames:** mirrored networking plus `*.localtest.me` names (`app.localtest.me`, `auth.localtest.me`) so Keycloak redirects work the same from the Windows browser and from containers.

- **Memory savers:** Compose profiles start only what is needed; OpenSearch single node with a 512 MB heap; a stub virus scanner instead of ClamAV; capped JVM heaps; CI-built images pulled instead of built.

- **Laptop (low-memory) mode:** the laptop never runs the full stack, kind or native builds; it is for working on one part at a time, and CI covers the rest. `task setup` sizes `.wslconfig` with memory at 75% of the machine's RAM, rounded down to a whole GB (the sample above is the 32 GB machine: 24 GB), and swap at 8 GB. `task dev -- <service> --stubs` runs one service from source with only the dependencies it declares (the same list that generates its NetworkPolicy), and replaces the services it calls with stubs generated from their contracts. The web app runs with `pnpm dev` against MSW mocks, a Go media worker against SeaweedFS and its broker alone, and unit and Testcontainers tests start only what each test needs.

- **Container engine:** Docker Desktop on the main machine. The laptop may use Docker Engine installed directly in WSL2 instead, which saves Docker Desktop's separate VM and GUI; it is the same Docker API, so Compose, Testcontainers, kind and Tilt work unchanged, but Docker Sandboxes are not available there. `task setup` accepts either. Raw containerd is not used locally, because the toolchain needs the Docker API; kind and k3s already run containerd underneath. The same goes for WSL 3.0's built-in containers (wslc): they run without Docker, but have no Docker API and no finished Compose support, so Testcontainers, kind and Tilt cannot use them; revisit if that changes.

- **Docker Sandboxes (optional):** Claude Code may run in a Docker Sandbox (a microVM with its own Docker daemon and no access to the host's) for unattended work on single-service tasks, such as one service with its Testcontainers tests. Never for the full stack, which would run a second time inside the sandbox. Check that sandboxes work from WSL2 before relying on them.

- **How `task setup` handles tools:** Java 25, Node 26, Go 1.27 and git 2.34 or newer are required and only reported if missing. pnpm, Task, lefthook, kind, Tilt, gitleaks and actionlint are installed at the versions pinned in the script (updated by Renovate); an older copy in `~/.local/bin` is replaced, an older copy elsewhere is reported. If one system package cannot be installed (for example ShellCheck without EPEL on RHEL-compatible systems, or outdated Arch package databases), the others are still installed and the message says what to do. Setup asks for a sudo password only at a terminal; otherwise it prints the command to run.

- **Native images** are built in CI, locally only occasionally and one at a time.

- **Known issues** in the troubleshooting runbook: clock drift after sleep (`sudo hwclock -s` fixes JWT errors), growing virtual disk (compact occasionally, keep 100 GB free).

- **GPU (phase two):** an NVIDIA GPU can be used from WSL2 through CUDA for the local assistant model.

The setup command checks these settings and prints exactly what to change if something is missing.

## Local automation: task commands

Every local action is a short `task` command (Taskfile), shared through an include from the `.github` repo, so all repos offer the same commands.

| Command                      | What it does                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `task setup`                 | Checks WSL2 settings, verifies the preinstalled Java 25, Node 26 LTS, Go 1.27 and Docker (Docker Desktop or Docker Engine in WSL2; its messages name both), installs what is missing (Liberica NIK 25, pnpm, Task, lefthook, kind, Tilt, gcc and the zlib headers for native images, jq, shellcheck, gitleaks, actionlint, unzip, curl), checks that gh can register signing keys and, if it is too old, reports it with a pointer to GitHub's install instructions for the distro, skips signing-key registration and cloning, and still runs the other checks, checks that gh is authenticated and an SSH key is registered with GitHub (git uses SSH), sets up SSH commit signing with that key (gpg.format ssh, commit.gpgsign true, an allowed-signers file), adds the missing gh scope with gh auth refresh -h github.com -s admin:ssh_signing_key, then registers the key on GitHub as a signing key with gh ssh-key add --type signing, installs Git hooks, clones the other repos. AI tools are opt-in: with --with-claude (or AI_TOOLS=claude in the gitignored .env next to scripts/setup.sh in the .github clone, a per-machine setting separate from the stack's runtime .env) it also installs Claude Code with the official installer if claude is missing and signs in once |
| `task up`                    | Starts the chosen implementation (`IMPL=micronaut` or `spring`) with Compose: pulls CI-built images for everything, runs migrations, seeds demo data                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `task up -- core`            | Starts only a profile (`core`, `reporting`, `mcp`, `search`, `observability`)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `task dev -- post-service`   | Builds and runs one service from source with hot reload; everything else uses pulled images; with --stubs, the services it calls are contract stubs and only its declared dependencies start (laptop mode)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `task down` / `task reset`   | Stops the stack / wipes `./.data` and reseeds                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `task test`                  | Unit and integration tests for what changed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `task review`                | On-demand AI review of the current branch (see AI code review); needs Claude Code, and without it says so and exits cleanly                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `task k8s:up`                | The same stack on a local kind cluster through Tilt, for Kubernetes testing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `task new:service -- <name>` | Generates a new service from the monorepo's generator                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| `task logs`, `task open`     | Follows logs; opens the app, Grafana, Keycloak and the API docs in the browser                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |

- Defaults need no arguments; `task --list` shows every command with a one-line description.

- The same commands are available as IDE tasks in IntelliJ and VS Code.

- CI calls the same `task` targets, so local runs and CI behave the same.

## Code quality checks

Checks run at three points: fast Git hooks locally, required checks on every pull request, and slower checks nightly.

**Git hooks (lefthook, seconds)**

- Formatting: Spotless (Java), Prettier (TypeScript), gofmt (Go).

- Pull requests are squash-merged only: the pull request title becomes the commit message and follows Conventional Commits.

- gitleaks blocks secrets before they reach a public repo.

**Pull request (required to merge)**

| Area                           | Checks                                                                                                                                                                                                                                                                                                                                       |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Java                           | Error Prone with NullAway, ArchUnit rules, JaCoCo coverage, banned dependencies (Lombok, Reactor as a direct dependency of services, since frameworks bring it in transitively; in the Micronaut implementation also Jackson Databind as a direct dependency, because Micronaut Serde replaces it there, while Spring uses Jackson natively) |
| Go                             | `golangci-lint`, `go vet`, `govulncheck`                                                                                                                                                                                                                                                                                                     |
| Frontend                       | ESLint, TypeScript strict type-check, `knip`, axe accessibility checks, bundle-size limit                                                                                                                                                                                                                                                    |
| All code                       | SonarQube Cloud quality gate (coverage on new code, duplication, maintainability, security hotspots), CodeQL                                                                                                                                                                                                                                 |
| Build and infrastructure files | `hadolint`, `actionlint`, `kubeconform`, `kube-linter`, Checkov                                                                                                                                                                                                                                                                              |
| Dependencies                   | GitHub dependency review, Trivy, licence check                                                                                                                                                                                                                                                                                               |
| Tests                          | Unit, Testcontainers integration and contract tests for the services a change touches                                                                                                                                                                                                                                                        |

**Nightly**

- Mutation testing: PIT (Java) and Stryker (TypeScript).

- Native-image builds and native tests for all services.

- Full end-to-end Playwright suite and a kind-cluster smoke test.

- OpenSSF Scorecard for every repo.

The SonarQube quality gate, the tests and a pull request title check (the title must follow Conventional Commits, because it becomes the squash commit message that release automation reads) are required status checks in the repository rulesets; nothing merges without them. SonarQube Cloud runs on the free OSS plan and is scanned from CI with Automatic Analysis turned off; the CI job waits for the quality gate result, and each scanned repository has its own SONAR_TOKEN secret. Scanned so far (phase 0): micronaut-platform, contracts, system-tests, ai-skills, and .github, which also gets a CI scan. Automatic Analysis is off for every SonarQube project, .github included; there are no exceptions.

## End-to-end and performance testing

Whole user journeys and load are tested from a separate `system-tests` repo, because these tests cover the frontend and all services together and run against both implementations; component, unit, integration and contract tests stay in the repos they test.

**End-to-end tests (Playwright, TypeScript)**

- One suite for both implementations: the UI and API contracts are identical, so a variable picks the Micronaut or Spring Boot stack, and passing on both shows they behave the same.

- Tests sign in as the seeded demo accounts for each role; a single test can drive two or three browser sessions to cover follow approvals, message requests, typing indicators, read receipts and presence.

- MFA runs automatically: authenticator codes are generated in the test, and passkeys use Playwright's virtual authenticator (Chromium).

- Each test creates its own data through the API and cleans up; no fixed waits; one retry in CI; unstable tests are tagged and quarantined until fixed.

- Every run checks accessibility with axe at key steps, compares screenshots of key screens, and saves a trace, video and screenshots for failures.

- Browsers: Chromium, Firefox and WebKit plus a mobile viewport; a subset of flows also runs in Finnish and Swedish.

- Selectors use roles and stable `data-testid` attributes, so UI changes rarely break tests.

| Area                        | Flows                                                                                                                                  |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Accounts                    | Register, verify (email read from Mailpit), sign in, enable MFA, switch language, delete account, download data                        |
| Posting                     | Post text and media to each audience, edit, remove, pin, react, reply, tags                                                            |
| Visibility (negative tests) | Visitors, non-followers, non-members and blocked users cannot see restricted content in feeds, search, tags, direct links or analytics |
| Social                      | Follow a public account, request to follow a private one and get approved, block                                                       |
| Groups and organizations    | Join a public group, request to join a private one, accept an organization invite with required MFA, set an organization status        |
| Messaging                   | Direct message, message request, group conversation, read receipts, typing, presence                                                   |
| Moderation                  | Report, admin removal with reason, notifications to author and reporter                                                                |
| Analytics and search        | Top-10 lists per period; search results respecting permissions                                                                         |

**Performance tests (k6, TypeScript)**

- Scenarios: feed reading, posting with media, search, messaging with many open real-time connections, and analytics queries.

- Thresholds follow the service-level objectives (e.g. p95 read latency under 300 ms); a run fails when a threshold is missed.

- Results go to the Grafana stack, so load and service metrics appear side by side; JVM and native images of both implementations are compared in the same dashboards.

**When they run**

| When                                       | What                                                                                                                                              |
|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Every pull request in an app repo          | The smoke set (about 10 critical flows): the PR's workflow checks out `system-tests` and runs it against a stack built with the PR's changes      |
| Every pull request in `system-tests`       | The changed tests against the latest images of both implementations                                                                               |
| Nightly                                    | The full end-to-end suite for both implementations and all browsers, plus a short performance run                                                 |
| After a deploy to the AWS test environment | The smoke set without the register-and-verify flow (self-registration is off there), signed in with that environment's generated demo credentials |
| On demand (`task perf`)                    | Full performance runs, locally or against the AWS test environment                                                                                |
| Later, when prod exists                    | Read-only production checks every 15 minutes with a dedicated monitoring account                                                                  |

## AI skills

Skills for AI coding tools live in the `ai-skills` repo and are layered by composition: generic coding, then language, then framework or technology, then application. Backend and frontend frameworks are separate plugins, so either can be replaced without touching the rest. The plugins below are shared by both implementations; each implementation plan adds its own backend framework, data and application plugins.

| Layer                          | Plugin             | Skills                                                                                                                                                                                                                                                                                                        | Mentions the app? |
|--------------------------------|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|
| 1\. Base                       | `core`             | coding-standards, secure-coding, testing-principles, git-workflow, api-design, event-design, mcp-design                                                                                                                                                                                                       | No                |
| 2\. Language                   | `java`             | java25, junit6, graalvm-native, maven-build (the Spring plan adds gradle-build)                                                                                                                                                                                                                               | No                |
| 2\. Language                   | `typescript`       | typescript, node-lts, web-testing (Vitest, MSW, Playwright, axe), vite; the plugin runs TypeScript 7's own language server                                                                                                                                                                                    | No                |
| 2\. Language                   | `go`               | go (idioms, errors, context and cancellation, goroutines and bounded concurrency), go-testing (table-driven tests, the race detector, integration tests with containers), go-modules (module layout, pinned dependencies, golangci-lint, govulncheck, static CGO-free builds for the distroless static image) | No                |
| 3\. Frontend framework         | `react`            | react19, react-testing-library, react-data, react-forms                                                                                                                                                                                                                                                       | No                |
| 3\. Technology                 | `infra`            | docker, k8s-operators, github-actions                                                                                                                                                                                                                                                                         | No                |
| 3\. Backend framework and data | per implementation | `micronaut` and `data` in the Micronaut plan; `spring` and the `data` additions in the Spring plan                                                                                                                                                                                                            | No                |
| 4\. Application                | per implementation | `app` in the Micronaut plan, `app-spring` in the Spring plan                                                                                                                                                                                                                                                  | Yes               |
| 4\. Application (shared repos) | `app-shared`       | app-frontend-binding, app-go-worker (each Go worker's --healthcheck argument and the Kafka and Pulsar adapters)                                                                                                                                                                                               | Yes               |
| Reviewers                      | `review`           | The AI code review team: the coordinator and the specialist reviewer subagents (see AI code review)                                                                                                                                                                                                           | No                |

**Conventions**

- Concepts sit low, framework code high: Kafka idempotency, MCP tool design and test philosophy live in `core`; `@KafkaListener`, `@Tool` and React hooks live in the framework plugins.

- Each `SKILL.md` opens with a "Builds on" line naming lower skills; references point only down or sideways, and framework plugins never reference each other.

- Unique skill names everywhere; plugin skills are namespaced (`java:java25`). Overrides are stated explicitly, never done by name shadowing.

- Narrow descriptions so the right skill triggers; short `SKILL.md` files with details in reference files.

- New frameworks (e.g. Quarkus, Vue) are added beside existing plugins; each repo enables only what it uses.

**Distribution.** The `ai-skills` repo is a Claude Code plugin marketplace. Each repo commits `.claude/settings.json` with `extraKnownMarketplaces` and `enabledPlugins`. Shared repos use `app-shared`, never an implementation's application plugin, so they stay implementation-neutral. `app-shared` holds `app-go-worker` and `app-frontend-binding` (moved from `app`).

| Repo            | Enabled plugins                                       |
|-----------------|-------------------------------------------------------|
| `frontend`      | `core`, `typescript`, `react`, `app-shared`, `review` |
| `media-workers` | `core`, `go`, `app-shared`, `review`                  |
| `system-tests`  | `core`, `typescript`, `app-shared`, `review`          |
| `contracts`     | `core`, `app-shared`, `review`                        |
| `deploy`        | `core`, `infra`, `app-shared`, `review`               |
| `identity`      | `core`, `java`, `infra`, `review`                     |
| `infra-aws`     | `core`, `infra`, `review`                             |
| `.github`       | `core`, `infra`, `review`                             |
| `ai-skills`     | `core`, `review`                                      |

Each plugin is enabled once it has been written; the `go` plugin is written at the start of phase 3, with the first media worker. Every code repo enables `review` (`platform-plans` is a read-only mirror and has none). Each implementation's backend repos use its own application plugin (`app` or `app-spring`) and are listed in that implementation plan. Service-specific domain skills live in each repo's `.claude/skills/`, and each repo's `AGENTS.md` lists its skill stack and non-negotiables. CI in `ai-skills` validates frontmatter, resolves "Builds on" references, and fails if a framework-neutral skill names a framework.

**Service overrides**

- A service may override a shared rule with a uniquely named local skill (e.g. `post-service-overrides`) that names the exact shared skill and rule, the replacement, the scope and the reason.

- Overrides are also listed in the repo's `AGENTS.md`, the tool-neutral instructions any coding agent reads, and each links an ADR. `CLAUDE.md` imports `AGENTS.md`, so Claude Code always has them loaded, and adds only the Claude-specific parts (skills plugins, subagents).

- Whole-stack differences disable a plugin and enable another in `.claude/settings.json`.

- CI lints overrides; recurring overrides are promoted into the shared skill.

- Each implementation plan lists its non-negotiables, which cannot be overridden.

## AI code review

A team of specialist reviewer agents, run by a coordinator, reviews changes on demand locally and automatically on pull requests; it advises, while tests and the quality gate decide.

| Specialist                     | Looks at                                                                                                                       | Runs when the change touches              |
|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------|
| Security                       | Auth and OpenFGA checks, input validation, secrets, leaks between audiences, injection                                         | Always                                    |
| Architecture and project rules | Database per service, app-mcp never touching a database, layering, records not Lombok, events vs direct calls, non-negotiables | Always                                    |
| Tests                          | Missing or weak tests, edge cases, whether tests assert behaviour                                                              | Always                                    |
| Data and migrations            | Expand-then-contract, indexes, CDC and reporting lockstep, GDPR fields and erasure                                             | Migrations, entities or documents, events |
| Concurrency and performance    | Virtual-thread pitfalls, pools, N+1 queries, caching, pagination                                                               | Java and Go service code                  |
| Frontend and accessibility     | React patterns, WCAG 2.2 AA, translations in all three languages                                                               | React or TypeScript code                  |
| Infrastructure                 | Dockerfiles, workflows, Kubernetes manifests, Terraform                                                                        | Those files                               |

- **Coordinator:** reads the diff, runs only the relevant specialists in parallel, merges their findings into one report sorted into must fix, should fix and nit, and removes duplicates.

- **Verification:** each must-fix and should-fix finding is checked against the actual code before it is shown; findings that do not hold up are dropped.

- **Rules:** all agents use the repo's `AGENTS.md` (through `CLAUDE.md`) and the layered skills, so they check the project's own rules. The agents ship in the `review` plugin of `ai-skills`, so every repo gets the same team.

**Locally, on demand only**

- `task review` from any repo, or a keyboard shortcut in the IDE; no arguments, no configuration after the one-time sign-in.

- Reviews committed and uncommitted changes against the base branch; `--staged` or a path narrows it, `--quick` runs one general reviewer only.

- Usually done in a minute or two; if nothing important is found, it says so in one line.

- In the same session, "fix the must-fix items" makes the changes for review.

**On pull requests, automatically**

- The Claude Code GitHub Action runs the same team when a PR is marked ready for review and posts only must-fix and should-fix items as comments; `@claude` answers follow-up questions in the PR.

- Advisory only: it is not a required check.

- Runs only for PRs from branches in the project's own repos, never from forks (the API key must not reach outside code); there is no override, since running it on fork code with secrets would need `pull_request_target`, which the security rules forbid. To review a fork PR, a maintainer checks it out (`gh pr checkout`) and runs `task review` locally. On the project's own PRs, adding the `ai-review` label runs the review on demand (for example on a draft, or again after changes); on fork PRs the label does nothing.

- Skips Renovate and Dependabot PRs.

## Build artifacts and container images

Everything CI builds is stored in GitHub Packages and built from a few shared Dockerfile templates, so the same signed image runs locally, in the test environment and in prod.

| Artifact                                                                       | Where                                 | Notes                                                                                                                                                                                                                      |
|--------------------------------------------------------------------------------|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Service images (JVM and native), Go media workers, BFF, MCP servers, frontend  | GitHub Container Registry (`ghcr.io`) | Named ghcr.io/\<owner\>/\<implementation\>/\<service\>, tagged \<commit\>-jvm or \<commit\>-native plus latest-jvm or latest-native; release version tags arrive with release automation; deployments pin the image digest |
| Kustomize bundles, OpenFGA model, reporting schemas                            | `ghcr.io` as OCI artifacts            | Versioned like images                                                                                                                                                                                                      |
| SBOMs, build provenance, signatures                                            | Attached to images in `ghcr.io`       | GitHub artifact attestations plus keyless cosign signing                                                                                                                                                                   |
| Shared Java libraries (Maven parents and starters, Gradle plugins and catalog) | GitHub Packages Maven registry        | Needs a token even for public packages                                                                                                                                                                                     |
| `web-common` and shared TypeScript packages                                    | GitHub Packages npm registry          | Needs a token                                                                                                                                                                                                              |
| Go shared modules                                                              | Git tags in the repo                  | No registry needed                                                                                                                                                                                                         |
| Test reports, coverage, Playwright traces                                      | GitHub Actions artifacts              | Kept 14 days                                                                                                                                                                                                               |

**Dockerfile templates**

- The platform ships four multi-stage templates: `java-jvm`, `java-native` (Liberica NIK in a Debian 13 build stage, see below), `go` and `nginx` (frontend); every service uses one. They live in the .github repo next to the reusable workflows, because the shared repos (frontend, Go media workers) use them as well as the two monorepos.

- Runtime images run as non-root, with health checks and OCI labels, on these pinned bases (by digest, updated by Renovate): `java-jvm` on distroless Java 25 (Debian 13), `java-native` on distroless `cc` (Debian 13), `go` on distroless `static` (CGO off), `nginx` on the official unprivileged nginx image. Every runtime base must be one Trivy can scan, because Trivy only matches OS packages against the vendor's own security advisories; Alpaquita is not among its sources. Native images are compiled in a Debian 13 build stage with Liberica NIK 25 installed from BellSoft's release archive (version and checksum pinned, updated by Renovate), so builder and runtime share the same glibc and a native executable can never need a newer one than the runtime has. BellSoft's NIK container images are not used as the builder: they are Alpaquita Stream, whose glibc (2.43 today) runs ahead of Debian 13's 2.41, and the 25 in their tags is the Java version, not an Alpaquita LTS. The native check on labeled pull requests builds the runtime image from the template and starts it with the smoke tests, the same as on publish, so a broken image fails the pull request instead of the release after merge. Non-root: the distroless images use their `nonroot` variant (UID 65532) and nginx its unprivileged variant; Kubernetes sets `runAsNonRoot` with that UID, and the Kyverno non-root policy rejects any image that would start as root. The runtime's distro is independent of the developers' WSL2 Ubuntu.

- **Health checks:** distroless images have no shell or HTTP tools, so every Java service and Go worker handles a `--healthcheck` argument that exits 0 when the service is healthy, and the image's `HEALTHCHECK` calls the binary with it; the nginx image uses `wget`.

- **Publishing gates:** before an image is pushed, the publish job smoke-tests it (starts as non-root, becomes healthy, answers a request) and fails if Trivy does not recognise the base image's OS, so an unscannable base can never ship.

- Multi-architecture: JVM, Go and frontend images are built for amd64 and arm64 with `docker buildx`; native images are built on matching amd64 and arm64 runners and merged into one manifest.

- Experiment: one Micronaut service is also built with Jib and one Spring Boot service with `bootBuildImage`; image size, build time, startup time, contents and vulnerabilities are compared in an ADR. These experiment images are for comparison only: built in a manual or nightly job, kept out of the deploy registry paths, and never deployed or used by Compose.

**Versioning and clean-up**

- Conventional Commits drive release-please in monorepo mode: each service gets its own version, changelog and tag (`post-service@1.4.0`).

- A scheduled workflow deletes untagged image versions and keeps the last 20 tagged versions per service.

- On AWS, an ECR pull-through cache with `ghcr.io` as upstream keeps images inside the EU region.

## Environments and deployment

The same images move through three environments, deployed by GitOps from the `deploy` repo; prod only ever runs images that already ran in the test environment.

**For now the main running environment is local.** Day-to-day development, demos and end-to-end tests run on the local stack; the AWS test environment is started only occasionally, and prod stays a target defined as code.

| Environment                        | Where                                                                                                                    | How it is updated                                                                                                       |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| Local                              | Docker Compose in WSL2; kind + Tilt for Kubernetes testing                                                               | `task up`, `task dev`, `task k8s:up`                                                                                    |
| AWS test (`aws-test`), on demand   | One EC2 instance in the EU region running k3s with the same Kustomize overlays as kind; data services run in the cluster | `task aws:up` creates it from code and deploys the latest images; it destroys itself after 4 hours (or `task aws:down`) |
| AWS prod (`aws-prod`), target only | The full setup from the architecture plans (EKS, managed databases, load balancer, CDN)                                  | Defined as code and checked in CI, but not deployed unless a budget is set aside; then the same promotion flow applies  |

- **Pull-request checks in `deploy`:** a kind cluster is created in GitHub Actions, the changed overlay is applied and an end-to-end smoke test runs before merge.

- **Database and schema migrations** run as Kubernetes Jobs (Argo CD sync hooks) before the new version rolls out, not at service start-up, so one failed migration stops the rollout instead of crash-looping pods; schema changes follow expand-then-contract. Locally `task up` runs the same migration containers.

- **Rollouts:** Kubernetes rolling updates with readiness probes and PodDisruptionBudgets; canary releases with Argo Rollouts are a later option.

- **Infrastructure:** `infra-aws` holds both the on-demand test setup and the full prod target. CI validates both on every PR (formatting, validation, Checkov, cost estimate with Infracost); `task aws:up` applies only the test setup through GitHub OIDC.

- **No feature flags:** features ship when they are ready; unfinished work stays on branches.

## Free-tier operating mode

Everything runs on free plans unless that is impossible; the only paid item that cannot be avoided is short-lived AWS compute for the test environment, which is covered by AWS's new-account credits.

| Need                                                        | Free option used                                                                                          | Notes                                                                                                                       |
|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Source code, CI minutes, packages, code scanning            | GitHub (public repos)                                                                                     | Actions on standard runners, Packages, CodeQL, secret scanning and Dependabot are free for public repos                     |
| Quality gate                                                | SonarQube Cloud                                                                                           | Free for public repos                                                                                                       |
| Dependency updates                                          | Renovate (GitHub app)                                                                                     | Free                                                                                                                        |
| AI review on pull requests                                  | Claude Code GitHub Action with your Claude subscription token (`CLAUDE_CODE_OAUTH_TOKEN`)                 | Uses the subscription's limits instead of separate API billing; the token is tied to the subscription of whoever created it |
| Observability                                               | Grafana stack self-hosted (local and in the on-demand cluster)                                            | No paid monitoring service                                                                                                  |
| Alerts                                                      | Grafana's alert list; CI failures open a GitHub issue                                                     | Email alerts come in a later phase                                                                                          |
| Emails from the app (Keycloak verification, password reset) | Mailpit locally and in the test environment (captures all mail in a web inbox)                            | No email is actually sent in phase one; real delivery comes in a later phase                                                |
| DNS and TLS                                                 | `*.localtest.me` locally; `sslip.io`-style hostnames and Let's Encrypt certificates for the test instance | No domain purchase needed                                                                                                   |
| AWS compute                                                 | New-account credits (USD 100, up to 200)                                                                  | Cover many hours of a single instance; the free plan ends after 6 months or when credits run out                            |

**AWS guardrails**

- AWS accounts opened after 15 July 2025 get credits instead of the old 12-month free tier, and the Free plan blocks some expensive services; the test setup is designed for that: no EKS control plane, no NAT gateway, no managed Kafka, OpenSearch, ElastiCache or Multi-AZ databases.

- The test instance is created on demand and destroyed after 4 hours by a scheduled check, so nothing runs while unused.

- AWS Budgets emails at USD 1, 10 and 25 of monthly spend, and an alert when credits fall below USD 20.

- Infracost shows the estimated monthly cost of every infrastructure change on its pull request.

Sources: [AWS Free Tier update](https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan), [AWS Free Tier terms](https://aws.amazon.com/free/terms), [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions).

## Security and public-repository rules

Because every repository is public, no secret ever enters a repository and outside code never gets credentials.

- **Secrets:** secret scanning with push protection and gitleaks hooks in every repo. AWS access only through GitHub OIDC, no stored keys. Runtime secrets in AWS Secrets Manager (External Secrets Operator); locally generated by `task setup` into an ignored `.env`. Fixed, documented demo passwords exist only in local seed data. For aws-test, `task aws:up` generates new demo passwords and TOTP secrets every time the environment is created, stores them in AWS Secrets Manager, and hands them to the seed job and the smoke tests; no aws-test credential is ever committed, and each one dies with the environment.

- **Pull requests from forks:** workflows use `pull_request`, never `pull_request_target` with fork code; first-time contributors need approval before workflows run; `GITHUB_TOKEN` is read-only by default and widened per job only where needed.

- **Runners:** GitHub-hosted only; no self-hosted runners on public repos.

- **Supply chain:** dependencies pinned and updated by Renovate; Actions pinned to commit SHAs, with one exception: the repositories call our own reusable workflows in `.github` at `@main`, so a merged change there takes effect in all of them at once; images signed (cosign keyless) with SBOM and provenance attestations; Trivy scans block critical vulnerabilities.

- **Cluster policies (Kyverno):** only signed images from the project's ghcr.io namespace, resource limits required, no privileged containers, non-root only.

- **Repository rulesets:** signed commits, linear history and required status checks on default branches, and every change goes through a pull request. No approval is required: the project has one developer and GitHub does not let authors approve their own pull requests, so the AI review is the second pair of eyes. Add a required approval when a second maintainer joins; CODEOWNERS per service folder. A personal account has no account-wide rulesets, so a script in the .github repo applies the same ruleset to every repo.

- **Reporting vulnerabilities:** `SECURITY.md` and GitHub private vulnerability reporting in every repo.

## Observability, alerting and housekeeping

All services and workers send metrics, logs and traces through OpenTelemetry to the Grafana open-source stack, the same locally and in AWS.

| Signal     | Local                                                 | AWS                                                                  |
|------------|-------------------------------------------------------|----------------------------------------------------------------------|
| Metrics    | Prometheus (all-in-one `grafana/otel-lgtm` container) | Prometheus or Mimir on EKS, or Amazon Managed Service for Prometheus |
| Logs       | Loki                                                  | Loki on EKS with S3 storage                                          |
| Traces     | Tempo                                                 | Tempo on EKS with S3 storage                                         |
| Dashboards | Grafana                                               | Grafana (or Amazon Managed Grafana)                                  |

- **Dashboards as code:** one standard service dashboard (requests, errors, latency, JVM or Go runtime, virtual threads), plus dashboards for CDC lag, reconciliation, the event stream and the reporting database, versioned in `deploy`.

- **Service-level objectives:** API availability 99.5 %, p95 latency under 300 ms for reads, reporting data fresher than 60 seconds, message delivery under 2 seconds; starting values to tune.

- **Alerts** go to Grafana's alert list, and CI failures open a GitHub issue; email alerts come later together with all other email sending; each alert links to its runbook.

- **Runbooks** live in `deploy/runbooks/`: restore, CDC repair, replication slot, failed migration, WSL2 troubleshooting.

**Housekeeping**

- AWS resources tagged with `project`, `implementation`, `environment` and `service`; AWS Budgets emails at USD 1, 10 and 25 of monthly spend (see Free-tier operating mode).

- Renovate groups updates weekly, auto-merges patch updates that pass all checks, and keeps platform versions aligned across both monorepos. Shared Renovate settings live in the .github repo (default.json) and every repo extends them; the project's own Maven modules are skipped.

- Old image versions, Actions artifacts and test-environment snapshots are cleaned up by scheduled workflows.

- DORA metrics (deployment frequency, lead time, change failure rate, recovery time) come from GitHub and Argo CD data on a Grafana dashboard.

## Open questions

**Decided**

- Free plans everywhere unless impossible; AWS only on demand within new-account credits.

- No feature flags.

- No email is sent in phase one; email alerts and app emails come in a later phase.

- SonarQube Cloud.

- Self-hosted Grafana stack for observability.

- Canary releases with Argo Rollouts come in a later phase.

No open DevOps questions remain.
