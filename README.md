# DeepSpaceCartel Skills

A small pack of project-agnostic [Agent Skills](https://agentskills.io/)
covering public standards and conventions — release & documentation
workflow, API design, data validation, web front ends (Next.js, accessibility), PostgreSQL row-level security, eventing, application security,
development environments, containers & Kubernetes, CI/CD, observability,
infrastructure as code, BDD test specifications, agent harnesses (Deep Agents), MCP servers (FastMCP), core software design
principles, production engineering (data safety, pipelines, capacity,
architecture review, infrastructure patterns, operations, builds), and
Agent Skills authoring itself. None of these are specific
to any one codebase — they document public standards and well-established
practice, and can be dropped into any project.

## Install

```
npx skills add DeepSpaceCartel/skills
```

Or install a single skill, e.g.:

```
npx skills add DeepSpaceCartel/skills/skills/semver
```

## Skills

Grouped the same way as [`skills.sh.json`](skills.sh.json) — keep the
two in sync when adding, moving, or removing a skill.

### Release & Documentation Workflow

Commit messages, changelogs, version numbers, architecture decisions,
and documentation structure.

| Skill | What it covers |
| --- | --- |
| [`adr`](skills/adr/SKILL.md) | Writing and maintaining Architecture Decision Records ([adr.github.io](https://adr.github.io/)) |
| [`conventionalcommits`](skills/conventionalcommits/SKILL.md) | Conventional Commits v1.0.0 message format ([conventionalcommits.org](https://www.conventionalcommits.org/en/v1.0.0/)) |
| [`docs`](skills/docs/SKILL.md) | The Divio documentation system — tutorials, how-to guides, reference, explanation ([docs.divio.com](https://docs.divio.com/documentation-system/)) |
| [`keepachangelog`](skills/keepachangelog/SKILL.md) | Writing a `CHANGELOG.md` in the Keep a Changelog 1.1.0 format ([keepachangelog.com](https://keepachangelog.com/en/1.1.0/)) |
| [`mkdocs`](skills/mkdocs/SKILL.md) | Building a documentation site with MkDocs + Material for MkDocs |
| [`semver`](skills/semver/SKILL.md) | Semantic Versioning 2.0.0 rules ([semver.org](https://semver.org/)) |

### API Design

Structuring REST API requests and responses.

| Skill | What it covers |
| --- | --- |
| [`jsonapi`](skills/jsonapi/SKILL.md) | JSON:API v1.1 response/request format — resources, relationships, CRUD, errors ([jsonapi.org](https://jsonapi.org/)) |
| [`openapi`](skills/openapi/SKILL.md) | OpenAPI 3.1/3.2 descriptions — paths, schemas, components, security schemes, tags, webhooks ([spec.openapis.org](https://spec.openapis.org/oas/v3.2.0.html)) |
| [`rfc9457`](skills/rfc9457/SKILL.md) | Problem Details for HTTP APIs error format ([RFC 9457](https://www.rfc-editor.org/info/rfc9457/)) |

### Data Validation

Describing and validating the shape of JSON data.

| Skill | What it covers |
| --- | --- |
| [`json-schema`](skills/json-schema/SKILL.md) | JSON Schema 2020-12 — validation keywords, `$ref`/`$dynamicRef`, vocabularies, annotations ([json-schema.org](https://json-schema.org/draft/2020-12)) |
| [`zod-contracts`](skills/zod-contracts/SKILL.md) | One Zod 4 schema shared by a TypeScript API and its front end — input vs output types, NestJS validation and serialization, JSON Schema and OpenAPI, forms, changing a contract safely ([zod.dev](https://zod.dev/)) |

### Web Front End

Building web application screens: framework behaviour and accessibility.

| Skill | What it covers |
| --- | --- |
| [`nextjs`](skills/nextjs/SKILL.md) | Next.js App Router in front of a separate API — server and client components, data access, sessions and cookies, caching, server actions, headers and CSP, self-hosting ([nextjs.org](https://nextjs.org/docs/app)) |
| [`web-accessibility`](skills/web-accessibility/SKILL.md) | WCAG 2.2 level AA for application screens — native HTML before ARIA, keyboard patterns, forms and errors, status messages, contrast, dragging, testing with axe-core and Playwright ([w3.org](https://www.w3.org/TR/WCAG22/)) |

### Databases

Protecting and separating data inside the database.

| Skill | What it covers |
| --- | --- |
| [`postgres-rls`](skills/postgres-rls/SKILL.md) | PostgreSQL row-level security as a second lock — policies, roles that bypass them, per-transaction settings behind PgBouncer, performance, migrations, tests ([postgresql.org](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)) |

### Eventing

Formats and envelopes for event-driven and pub-sub systems.

| Skill | What it covers |
| --- | --- |
| [`cloudevents`](skills/cloudevents/SKILL.md) | CloudEvents v1.0 event format — context attributes, JSON format, protocol bindings, extensions ([cloudevents.io](https://cloudevents.io/)) |

### Application Security

Security requirements and verification standards for building and
assessing applications.

| Skill | What it covers |
| --- | --- |
| [`access-control`](skills/access-control/SKILL.md) | Who may see and change which record — roles from memberships, ownership and tenant checks on every query, sharing, invitations and claiming, 404 vs 403, audit logs, attack tests ([owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)) |
| [`oauth-oidc`](skills/oauth-oidc/SKILL.md) | OAuth 2.0 and OpenID Connect sign-in — code flow with PKCE, a backend for the browser, checking access tokens in an API, sessions, refresh and logout, Keycloak ([RFC 9700](https://www.rfc-editor.org/info/rfc9700/)) |
| [`owasp-asvs`](skills/owasp-asvs/SKILL.md) | OWASP Application Security Verification Standard v5.0.0 — verification levels, requirement chapters, compliance assessment ([owasp.org](https://owasp.github.io/www-project-application-security-verification-standard/)) |

### Agent Tooling

Building and structuring capabilities for AI agents.

| Skill | What it covers |
| --- | --- |
| [`deepagents`](skills/deepagents/SKILL.md) | Building agents with LangChain's Deep Agents SDK — harness, backends and sandboxes, subagents, human-in-the-loop, memory, skills, production, the `dcode` CLI ([docs.langchain.com](https://docs.langchain.com/oss/python/deepagents/overview)) |
| [`fastmcp`](skills/fastmcp/SKILL.md) | Building MCP servers, clients and apps in Python with FastMCP 4 — tools, resources, both protocol eras, composition, middleware, auth, deployment, CLI, upgrading ([gofastmcp.com](https://gofastmcp.com)) |
| [`skill`](skills/skill/SKILL.md) | Writing, structuring, and reviewing Agent Skills — the `SKILL.md` format itself ([agentskills.io](https://agentskills.io/)) |

### Development Environments

Configuring reproducible, containerized development environments.

| Skill | What it covers |
| --- | --- |
| [`devcontainer`](skills/devcontainer/SKILL.md) | The Development Container Specification — `devcontainer.json`, Features (choosing trusted ones, authoring, testing), Templates, image metadata, distribution ([containers.dev](https://containers.dev/)) |

### Containers & Kubernetes

Building container images and packaging workloads for Kubernetes.

| Skill | What it covers |
| --- | --- |
| [`container-images`](skills/container-images/SKILL.md) | Dockerfiles and image builds — multi-stage, caching, minimal bases, non-root, build secrets, multi-arch ([docs.docker.com](https://docs.docker.com/build/building/best-practices/)) |
| [`helm-charts`](skills/helm-charts/SKILL.md) | Authoring and reviewing Helm charts — values, helpers, hooks, dependencies, testing, upgrade semantics ([helm.sh](https://helm.sh/docs/chart_best_practices/)) |
| [`kubernetes`](skills/kubernetes/SKILL.md) | Which Kubernetes tool to pick and how to run it — KEDA queue-driven Jobs, Karpenter, Kueue, GPUs, GitOps (Flux vs Argo CD), multi-cluster, operators vs a Postgres queue, Kyverno v1 policies, Talos, debugging, recently changed facts ([kubernetes.io](https://kubernetes.io/docs/)) |

### CI/CD

Authoring and hardening continuous integration and delivery workflows, and automating dependency updates.

| Skill | What it covers |
| --- | --- |
| [`dependabot`](skills/dependabot/SKILL.md) | Dependabot `dependabot.yml` — ecosystems, grouping, cooldown, security vs version updates, private registries, safe auto-merge ([docs.github.com](https://docs.github.com/en/code-security/dependabot)) |
| [`github-actions`](skills/github-actions/SKILL.md) | GitHub Actions workflows — least-privilege permissions, SHA pinning, fork-PR safety, OIDC, self-hosted runners ([docs.github.com](https://docs.github.com/en/actions)) |

### Observability

Structured logging and telemetry conventions.

| Skill | What it covers |
| --- | --- |
| [`structured-logging`](skills/structured-logging/SKILL.md) | Structured logs and trace correlation per OpenTelemetry — the log data model, semantic conventions, cardinality ([opentelemetry.io](https://opentelemetry.io/docs/specs/otel/logs/data-model/)) |

### Infrastructure as Code

Building and publishing Terraform providers.

| Skill | What it covers |
| --- | --- |
| [`terraform-provider`](skills/terraform-provider/SKILL.md) | Terraform providers with the Plugin Framework — schema, CRUD, import, acceptance tests, docs, Registry release ([developer.hashicorp.com](https://developer.hashicorp.com/terraform/plugin/framework)) |

### Testing & Behavior Specification

Writing behavior-driven test specifications and acceptance criteria.

| Skill | What it covers |
| --- | --- |
| [`gherkin`](skills/gherkin/SKILL.md) | Writing clear, maintainable Gherkin `.feature` files for BDD — declarative style, Background/Scenario Outline usage, tags |

### Software Design Principles

Core, language-agnostic design principles for writing and reviewing code.

| Skill | What it covers |
| --- | --- |
| [`core-principles`](skills/core-principles/SKILL.md) | Sixteen design principles — KISS, DRY, YAGNI, Separation of Concerns, SRP, High Cohesion, Low Coupling, Composition over Inheritance, Information Hiding, Encapsulation, Program to an Interface, Fail Fast, Explicitness, Least Surprise, Least Privilege, Defensive Programming — with a symptom-to-principle lookup, conflict tie-breakers, and a reference per principle |

### Engineering Practices

Time-tested, source-backed workflows for everyday engineering tasks.

| Skill | What it covers |
| --- | --- |
| [`engineering-practices`](skills/engineering-practices/SKILL.md) | Time-tested workflows for everyday engineering tasks — testing, debugging, refactoring, database migrations, reliability, security, API evolution, performance, release engineering — each with what agents get wrong, a procedure and a checklist, grounded in canonical sources |

### Production Engineering

Designing, sizing, reviewing and operating production systems: data protection, pipelines, capacity, architecture review, infrastructure patterns, operations, and builds.

| Skill | What it covers |
| --- | --- |
| [`architecture-review`](skills/architecture-review/SKILL.md) | Vendor-neutral architecture reviews — well-architected pillars with a Google/AWS/Azure crosswalk, failure-mode analysis per component and journey, production readiness reviews and launch checklists, findings with owners |
| [`build-systems`](skills/build-systems/SKILL.md) | Fast, correct builds and tests — hermeticity and reproducibility, when to adopt Bazel or Buck2 (and the cheaper steps first), remote caching and execution over the Remote Execution API, test sharding and caching, polyglot monorepos with Python, Go and Rust |
| [`data-integrity`](skills/data-integrity/SKILL.md) | Protecting stored data — RPO/RTO, backups and continuous WAL archiving, restore drills, where state lives, WAL and disk growth, corruption and bad writes, disaster recovery, safe deletion |
| [`data-pipelines`](skills/data-pipelines/SKILL.md) | Running ingestion, crawler and ETL pipelines — freshness and per-field completeness SLIs, proving a read complete before acting on absence, our-side vs source failures, idempotent checkpointed stages, backfills and shadow runs, dead-letter queues and per-source rate limits |
| [`infrastructure-patterns`](skills/infrastructure-patterns/SKILL.md) | Infrastructure pattern catalog — caching, scaling, messaging (outbox, CQRS, sagas, dead-letter queues) and infrastructure-level resilience (failover across zones, probes, disruption budgets, autoscaling, mesh retries and outlier ejection, rate limits, load shedding, static stability, cells), each in code and in infrastructure |
| [`production-operations`](skills/production-operations/SKILL.md) | Running a production service — monitoring design, dead-man's switches and expiry checks, page vs ticket, on-call for small teams and agents, incident roles and state docs, runbooks and safe operator commands, toil, config rollout and canary analysis |
| [`secure-reliable-systems`](skills/secure-reliable-systems/SKILL.md) | Where security and reliability meet (after Building Secure and Reliable Systems) — safe admin proxies and break-glass, credential rotation and expiry chains, compromise recovery and tamper-resistant audit logs, DoS defence, crawler fleets as good citizens |
| [`system-design`](skills/system-design/SKILL.md) | Requirements to a concrete, sized design (NALSD) — back-of-the-envelope estimates, capacity planning with a limits inventory and runway dates, Kubernetes requests/limits and OOM kills, single points of failure, failure domains, leader election and distributed cron |

## License

MIT, see [LICENSE](LICENSE).
