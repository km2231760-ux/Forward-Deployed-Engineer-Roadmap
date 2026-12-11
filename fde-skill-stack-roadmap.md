# The FDE Skill Stack: Everything Modern Engineers Need to Learn

> The complete, free **Forward Deployed Engineer (FDE) roadmap** for 2027: skills, projects, playbooks, interview questions and career guide.

<p align="center">
  <a href="#the-fde-skill-stack"><img alt="License: CC BY-SA 4.0" src="https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue"></a>
  <a href="#the-fde-skill-stack"><img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-brightgreen"></a>
  <img alt="Layers" src="https://img.shields.io/badge/layers-11-6a4ce2">
  <img alt="Projects" src="https://img.shields.io/badge/projects-12-f47230">
  <img alt="Updated" src="https://img.shields.io/badge/updated-Dec%202026-informational">
</p>

<p align="center">
  <b>The complete, free Forward Deployed Engineer (FDE) roadmap.</b><br>
  The skills, projects, field templates and interview prep you need to become an FDE in 2027, in one place.
</p>

<p align="center">
  <a href="#the-roadmap-layer-by-layer"><b>Roadmap</b></a> ·
  <a href="fde-portfolio-projects.md"><b>Projects</b></a> ·
  <a href="#field-playbooks"><b>Playbooks</b></a> ·
  <a href="#95-fde-interview-questions"><b>Interview prep</b></a> ·
  <a href="#fde-career-guide"><b>Career</b></a> ·
  <a href="#why-learn-this-now"><b>Market data</b></a> ·
  <a href="#fde-faq"><b>FAQ</b></a> ·
  <a href="#fde-glossary"><b>Glossary</b></a> ·
  <a href="#how-to-use-this-guide"><b>Checklist</b></a>
</p>

---

## Inside this guide

- [The roadmap, layer by layer](#the-roadmap-layer-by-layer)
- [12 portfolio projects in detail](fde-portfolio-projects.md)
- [Field playbooks](#field-playbooks)
- [95 FDE interview questions](#95-fde-interview-questions)
- [FDE career guide](#fde-career-guide)
- [FDE FAQ](#fde-faq)
- [FDE glossary](#fde-glossary)
- [How to use this guide](#how-to-use-this-guide)

## What is a Forward Deployed Engineer (FDE)?

A **Forward Deployed Engineer (FDE)** is a software engineer who works directly with customers to turn a product, often an AI model or platform, into a working solution inside the customer's real systems. FDEs discover the actual problem, write production code against messy data and legacy integrations, deploy it securely, prove the value with metrics, and feed what they learn back to the product team.

- **FDE full form:** Forward Deployed Engineer. Palantir, which pioneered the role, calls it *Forward Deployed Software Engineer* (FDSE).
- **What is FDE in AI?** At AI companies, the FDE takes a model or agent platform from demo to production for a specific customer: the data, the integrations, the evals, the security review and the rollout.
- **FDE vs software engineer:** a software engineer builds one product for many customers. An FDE builds solutions *with* specific customers, on site or embedded, and owns the outcome. See [FDE vs other roles](#fde-vs-other-roles).

## Why learn this now

Search interest in "fde" in India grew **about 25× in twelve months** (Google Trends, Dec 2025 – Dec 2026). India now ranks **3rd in the world** for interest in the role. The fastest-rising searches are *fde course*, *fde roadmap* and *claude fde path*: people want a structured way in. [See the full market data →](#why-learn-this-now)

AI labs, data platforms and AI-native startups have all built FDE teams, because getting AI to work inside a real enterprise is harder than building the model. Global capability centres in Bengaluru and Hyderabad are following.

## The FDE Skill Stack

Most FDE roadmaps stop at "learn RAG and agents". That makes you an AI engineer. The layers on top, **customer discovery** and **delivery**, are what make you a Forward Deployed Engineer.

| Layer | What you learn | Time | Go |
| --- | --- | --- | --- |
| **L0** · What FDEs Actually Do | Role, full form, origin at Palantir, responsibilities, the engagement lifecycle, a week in the life | 2 days | [Start here](#l0--what-forward-deployed-engineers-actually-do) |
| **L1** · Engineering Foundations | Python, TypeScript, Git, Linux and shell, HTTP, testing, debugging unfamiliar code | 3 weeks | [Open](#l1--engineering-foundations) |
| **L2** · Data & SQL | SQL, data modelling, ETL/ELT, pandas/Polars, dbt, warehouses, cleaning messy customer data | 2 weeks | [Open](#l2--data--sql) |
| **L3** · Backend, APIs & Integrations | REST, webhooks, FastAPI, OAuth 2.0 / OIDC / SAML SSO, queues, retries, idempotency, Salesforce, SAP, ServiceNow | 2 weeks | [Open](#l3--backend-apis--integrations) |
| **L4** · Cloud, DevOps & Deployment | Docker, Kubernetes, Terraform, AWS/GCP/Azure, CI/CD, VPC, DNS, TLS, on-prem and air-gapped deployments | 2 weeks | [Open](#l4--cloud-devops--deployment) |
| **L5** · LLM & GenAI Engineering | How LLMs work, model selection, prompt and context engineering, structured outputs, embeddings, RAG, cost and latency | 3 weeks | [Open](#l5--llm--genai-engineering) |
| **L6** · Agents, Tools & MCP | Tool calling, agent loops, workflows vs agents, Model Context Protocol, Agent SDKs, human-in-the-loop, voice agents | 3 weeks | [Open](#l6--agents-tools--mcp) |
| **L7** · Evals, Observability & Reliability | Golden datasets, LLM-as-judge, regression evals in CI, tracing, guardrails, fallbacks, incident response | 2 weeks | [Open](#l7--evals-observability--reliability) |
| **L8** · Security, Privacy & Compliance | OWASP Top 10 for LLMs, prompt injection, PII redaction, RBAC, secrets, SOC 2, GDPR, HIPAA, India's DPDP Act | 1.5 weeks | [Open](#l8--security-privacy--compliance) |
| **L9** · Customer Discovery & Consulting | Discovery calls, problem framing, scoping, demos, stakeholder management, writing for executives | 2 weeks + ongoing | [Open](#l9--customer-discovery--consulting) |
| **L10** · Delivery & Product Sense | POC → pilot → production, adoption, change management, feedback to product, handoff | 1 week + ongoing | [Open](#l10--delivery--product-sense) |

Every layer follows the same format: why it matters to an FDE, a skill map, a lesson that actually teaches, a real customer scenario, a hands-on lab, a readiness checkpoint and interview questions.

## The FDE engagement lifecycle

Everything in this repo maps to the work an FDE does on a real customer engagement:

```mermaid
flowchart LR
    A[Discover<br/>problem, users, data] --> B[Scope<br/>success metrics, risks]
    B --> C[Prototype<br/>POC in days, not months]
    C --> D[Pilot<br/>real users, evals, security review]
    D --> E[Production<br/>deploy, monitor, support]
    E --> F[Expand or hand off<br/>runbook, feedback to product]
    F -. new use case .-> A
```

## Pick your track

| You are… | Go deep on | Skim | Start with |
| --- | --- | --- | --- |
| Backend / full-stack developer (SDE → FDE) | L5–L10 | L1–L3 | [L0](#l0--what-forward-deployed-engineers-actually-do) → [L5](#l5--llm--genai-engineering) |
| Data / ML engineer | L3, L4, L6–L10 | L2, L5 | [L0](#l0--what-forward-deployed-engineers-actually-do) → [L3](#l3--backend-apis--integrations) |
| Fresher or final-year student | L1–L7 in order | none | [L0](#l0--what-forward-deployed-engineers-actually-do) → [L1](#l1--engineering-foundations) |
| Solutions / sales / support engineer | L1–L7 | L9 | [L0](#l0--what-forward-deployed-engineers-actually-do) → [L1](#l1--engineering-foundations) |

The full tracks and a **16-week study plan** are in the [roadmap index](#the-roadmap-layer-by-layer).

## 12 portfolio projects, written as customer briefs

Tutorial projects all look the same to a hiring manager. These projects are written the way an FDE receives work: a customer, a messy problem, constraints, and acceptance criteria you must hit.

| # | Project | Customer | Layers |
| --- | --- | --- | --- |
| P01 | [Messy data to warehouse](fde-portfolio-projects.md#p01--messy-data-to-a-clean-warehouse) | FMCG distributor with Tally and Excel exports | L1, L2 |
| P02 | [CRM sync integration](fde-portfolio-projects.md#p02--two-way-crm-sync) | B2B SaaS with Salesforce/HubSpot | L3 |
| P03 | [Deploy into a customer VPC](fde-portfolio-projects.md#p03--deploy-into-a-customer-vpc) | Regulated enterprise, no public egress | L4 |
| P04 | [RAG policy assistant](fde-portfolio-projects.md#p04--rag-policy-and-claims-assistant) | Insurer's policy and claims documents | L5, L7 |
| P05 | [Text-to-SQL analytics](fde-portfolio-projects.md#p05--text-to-sql-analytics-for-an-ops-team) | Operations team on a read-only replica | L2, L5, L8 |
| P06 | [Support triage agent](fde-portfolio-projects.md#p06--support-triage-agent) | SaaS helpdesk | L6 |
| P07 | [MCP server for an internal system](fde-portfolio-projects.md#p07--mcp-server-for-an-internal-system) | HR or inventory system | L6, L8 |
| P08 | [Document extraction pipeline](fde-portfolio-projects.md#p08--invoice-and-kyc-document-extraction-pipeline) | NBFC invoices and KYC documents | L5, L8 |
| P09 | [Voice booking agent](fde-portfolio-projects.md#p09--bilingual-voice-booking-agent) | Clinic chain, Hindi and English | L6, L7 |
| P10 | [Eval and observability harness](fde-portfolio-projects.md#p10--eval-and-observability-harness) | Existing LLM app with no evals | L7 |
| P11 | [LLM red team and hardening](fde-portfolio-projects.md#p11--red-team-and-harden-a-customer-chatbot) | Customer-facing chatbot | L8 |
| P12 | [Capstone: a full engagement](fde-portfolio-projects.md#p12--capstone-simulate-a-full-fde-engagement) | Discovery to handoff, end to end | All |

## Field playbooks: the documents real FDEs write

Code is half the job. These templates are the other half, ready to copy into your next engagement or project:

[Discovery call guide](#field-playbooks) · [Scoping doc](#field-playbooks) · [POC plan](#field-playbooks) · [Eval plan](#field-playbooks) · [Deployment readiness checklist](#field-playbooks) · [Weekly customer update](#field-playbooks) · [Handoff runbook](#field-playbooks) · [Incident postmortem](#field-playbooks)

## FDE interview prep

- **[How FDE interviews work](#95-fde-interview-questions):** the rounds (practical coding, decomposition, system design, customer role-play, behavioural) and a 4-week prep plan
- **[Question bank](#95-fde-interview-questions):** 90+ FDE interview questions with what a strong answer covers
- **[Decomposition cases](#95-fde-interview-questions):** six worked "a customer wants AI for X" cases
- **[Customer role-plays](#95-fde-interview-questions):** eight high-pressure scenarios, from an outage to a cost shock

## Career

- [FDE vs software engineer, solutions engineer, AI engineer and more](#fde-vs-other-roles)
- [Companies hiring FDEs and how to find the roles](#fde-career-guide)
- [FDE salary and compensation: how it is structured](#fde-career-guide)
- [FDE in India: Bengaluru, Hyderabad and beyond](#fde-in-india)
- [Resume and portfolio for FDE roles](#resume-and-portfolio)
- [Your first 90 days as an FDE](#your-first-90-days)

## The roadmap, layer by layer

Each layer lists what you will be able to do, the skills and keywords to learn, free resources, and a checkpoint that tells you when you are ready to move on.

### L0 · What Forward Deployed Engineers Actually Do

> Layer 0 of 10 · Time: ~2 days · Level: Orientation

**Why start here:** Most people who search "what is an FDE" get a one-line definition and a job ad. That is not enough to plan two to six months of learning. This layer explains what a Forward Deployed Engineer (FDE) is, where the role came from, what the work looks like week to week, and which traits separate good FDEs from engineers who simply sit closer to customers. Every later layer makes more sense once you know the job it serves.

#### What you will be able to do

- Explain the FDE full form, the FDE meaning and what FDE means in AI companies, in two sentences.
- Describe how the role started at Palantir and why AI labs and AI startups adopted it in 2025 and 2026.
- Walk through a full customer engagement, from first discovery call to production handoff.
- List the core FDE roles and responsibilities and say which skill layer each one depends on.
- Tell an FDE role apart from software engineer, solutions engineer and consultant roles in a job description.
- Decide whether the role fits you, and which learner track in this roadmap to follow.

#### Roles and responsibilities

| Responsibility | What it looks like in practice | Main layers |
| --- | --- | --- |
| Discover the real problem | Run discovery calls, sit with end users, read their data, write the problem statement the customer signs off on | [L9](#l9--customer-discovery--consulting) |
| Scope and plan | Turn a vague ask ("we want AI for claims") into a scoped plan with success metrics, risks and a timeline | [L9](#l9--customer-discovery--consulting), [L10](#l10--delivery--product-sense) |
| Get to the customer's data | Connect to warehouses, APIs, SharePoint, PDFs, CRMs; clean and model what you find | [L2](#l2--data--sql), [L3](#l3--backend-apis--integrations) |
| Build the solution | Write production-quality code fast: pipelines, services, LLM apps, agents, internal tools | [L1](#l1--engineering-foundations), [L5](#l5--llm--genai-engineering), [L6](#l6--agents-tools--mcp) |
| Deploy inside the customer's environment | Ship into their cloud account, VPC or on-prem cluster, under their security rules | [L4](#l4--cloud-devops--deployment), [L8](#l8--security-privacy--compliance) |
| Prove it works | Build eval sets, dashboards and before/after metrics the customer trusts | [L7](#l7--evals-observability--reliability) |
| Keep it safe and compliant | Handle PII, access control, audit logs, prompt injection, data residency | [L8](#l8--security-privacy--compliance) |
| Drive adoption | Train users, collect feedback, iterate weekly, report to sponsors | [L9](#l9--customer-discovery--consulting), [L10](#l10--delivery--product-sense) |
| Feed the product | Turn repeated customer needs into feature requests, reusable components and docs | [L10](#l10--delivery--product-sense) |
| Hand off cleanly | Leave runbooks, ownership and training so the system survives after you leave | [L10](#l10--delivery--product-sense) |

#### Free resources

- [roadmap.sh](https://roadmap.sh/): role roadmaps for the engineering foundations you will need in L1 to L4.
- [Anthropic courses on GitHub](https://github.com/anthropics/courses): free, hands-on material on building with Claude, a good feel for AI FDE work.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook): worked examples of real LLM application patterns.
- [System Design Primer](https://github.com/donnemartin/system-design-primer): the systems thinking FDE interviews test.

---
[All layers](#the-roadmap-layer-by-layer) · [L1 · Engineering Foundations →](#l1--engineering-foundations)

#### Checkpoint: you're ready when

- [ ] You can give the FDE full form and a two-sentence definition without notes.
- [ ] You can explain Deltas and Echoes at Palantir and how most companies merge the two today.
- [ ] You can draw the engagement lifecycle from memory, including the loops back.
- [ ] You can explain why AI companies need FDEs to get models into production.
- [ ] You can name at least six FDE roles and responsibilities and the layer each depends on.
- [ ] You have chosen a learner track and know which layers to start with.

### L1 · Engineering Foundations

> Layer 1 of 10 · Time: ~3 weeks · Level: Core

**Why Forward Deployed Engineers need this:** A Forward Deployed Engineer (FDE) works in someone else's environment, on someone else's laptop policy, against someone else's systems, often with a deadline measured in days. You do not have a platform team next to you. You need to write clean Python or TypeScript quickly, debug unfamiliar failures calmly, and leave code the customer's team can maintain after you leave.

#### What you will be able to do

- Write idiomatic, typed Python and TypeScript for scripts, services and data jobs.
- Use Git confidently, including branching, rebasing, recovering mistakes and reviewing others' work.
- Work in a Linux shell on a remote machine you have never seen before.
- Explain what happens on the wire during an HTTP request and debug it with curl.
- Write tests that catch real regressions and run them in CI.
- Debug systematically: reproduce, isolate, form a hypothesis, prove it.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Python | types and type hints, dataclasses, pydantic, async/await, context managers, generators, packaging with uv/pip, virtual environments | Must |
| TypeScript | types, interfaces, generics, async/await, Node.js runtime, npm/pnpm, zod | Must |
| Git | branching, rebase vs merge, reflog, cherry-pick, conventional commits, PR review | Must |
| Linux and shell | filesystem, permissions, processes, systemd, ssh, scp, tmux, grep/sed/awk/jq, environment variables | Must |
| HTTP and networking basics | methods, status codes, headers, cookies, TLS, DNS, proxies, curl | Must |
| Testing | pytest, fixtures, mocking, property-based tests, contract tests, test pyramid | Must |
| Debugging | logs, debuggers (pdb, VS Code), bisecting, reading stack traces, minimal repro | Must |
| Code quality | linters (ruff, eslint), formatters, type checkers (mypy, pyright, tsc), readable structure | Should |
| DSA for FDEs | hash maps, sorting, two pointers, BFS/DFS, heaps, complexity reasoning | Should |
| Concurrency | threads vs processes vs async, rate-limited fan-out, timeouts, cancellation | Should |
| Regex and text processing | anchors, groups, lazy vs greedy, when not to use regex | Should |
| AI coding tools | Claude Code, Cursor, Copilot; reviewing generated code, writing good task prompts | Should |
| A second backend language | Go or Java for customer stacks that run on the JVM or Go | Bonus |

#### Free resources

- [The Python tutorial](https://docs.python.org/3/tutorial/): the official, still-excellent starting point.
- [TypeScript documentation](https://www.typescriptlang.org/docs/): the handbook covers everything in this layer.
- [Pro Git book](https://git-scm.com/book/en/v2): free and complete.
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/): shell, Git, debugging and tooling from MIT.
- [The Art of Command Line](https://github.com/jlevy/the-art-of-command-line): dense, practical shell reference.
- [MDN: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP): the clearest reference on HTTP.
- [uv](https://github.com/astral-sh/uv): fast Python package and project manager.

---
[← L0 · What FDEs Do](#l0--what-forward-deployed-engineers-actually-do) · [All layers](#the-roadmap-layer-by-layer) · [L2 · Data & SQL →](#l2--data--sql)

#### Checkpoint: you're ready when

- [ ] You can build a typed Python package with a locked environment that installs cleanly on a fresh machine.
- [ ] You can write a small TypeScript service that validates input at runtime.
- [ ] You can recover a "lost" commit and explain rebase vs merge to a colleague.
- [ ] You can diagnose a failing HTTP call from curl output: DNS, TLS, proxy or application error.
- [ ] You write tests before fixing a reported bug, so it cannot come back unnoticed.
- [ ] You can find the cause of a failure on an unfamiliar Linux server using logs and standard tools.

### L2 · Data & SQL

> Layer 2 of 10 · Time: ~2 weeks · Level: Core

**Why Forward Deployed Engineers need this:** Almost every Forward Deployed Engineer (FDE) engagement starts with the customer's data, and that data is never as clean as the sales call suggested. Before you can build a dashboard, a RAG assistant or an agent, you have to find the data, understand it, clean it and model it. SQL is the language you will use for most of that, in every warehouse and database you meet.

#### What you will be able to do

- Write correct, readable SQL with joins, aggregations, window functions and CTEs.
- Profile an unfamiliar dataset in an hour and write down what is wrong with it.
- Design a simple dimensional model (facts and dimensions) for a customer's reporting needs.
- Build a repeatable ETL or ELT pipeline with tests, using Python and dbt.
- Handle real-world mess: duplicates, inconsistent IDs, encodings, time zones and late-arriving data.
- Choose sensibly between Postgres, a cloud warehouse and DuckDB for a given job.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Core SQL | SELECT, WHERE, GROUP BY, HAVING, JOIN types, NULL semantics, CASE, subqueries | Must |
| Analytical SQL | CTEs, window functions (ROW_NUMBER, LAG, SUM OVER), QUALIFY, date functions | Must |
| Data profiling | row counts, null rates, distinct counts, min/max, distributions, key uniqueness | Must |
| Data modelling | normalisation, star schema, fact vs dimension tables, grain, slowly changing dimensions | Must |
| ETL / ELT | extract, load, transform, incremental loads, idempotent jobs, backfills | Must |
| Python data tools | pandas, Polars, DuckDB, pyarrow, Parquet | Must |
| dbt | models, sources, tests, refs, incremental models, documentation | Should |
| Warehouses | Snowflake, BigQuery, Databricks, Redshift: storage vs compute, partitions, cost | Should |
| Data quality | constraints, dbt tests, anomaly checks, reconciliation against source totals | Must |
| Entity resolution | fuzzy matching, normalisation, blocking, survivorship rules | Should |
| Time and encoding | UTC vs local time (IST), time zones, UTF-8, BOMs, Excel date serials | Must |
| Orchestration | cron, Airflow, Dagster, Prefect basics; retries and alerting | Bonus |

#### Free resources

- [PostgreSQL documentation](https://www.postgresql.org/docs/): the tutorial and the SQL reference are both excellent.
- [DuckDB](https://github.com/duckdb/duckdb): in-process SQL engine for files and fast exploration.
- [Polars](https://github.com/pola-rs/polars): fast DataFrame library for Python.
- [dbt Core](https://github.com/dbt-labs/dbt-core): transformation framework used in modern data stacks.
- [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp): free, project-based course covering warehouses, pipelines and orchestration.

---
[← L1 · Engineering Foundations](#l1--engineering-foundations) · [All layers](#the-roadmap-layer-by-layer) · [L3 · Backend, APIs & Integrations →](#l3--backend-apis--integrations)

#### Checkpoint: you're ready when

- [ ] You can write a window-function query for "latest record per key" and "change vs previous period" without looking it up.
- [ ] You check row counts before and after every join that matters.
- [ ] You can profile a new dataset and list its problems within an hour.
- [ ] You can state the grain of every fact table you design.
- [ ] Your pipelines are idempotent and tested, and you can backfill a date range safely.
- [ ] You can explain to a non-technical stakeholder why your total differs from theirs, with the exact reason.

### L3 · Backend, APIs & Integrations

> Layer 3 of 10 · Time: ~2 weeks · Level: Core

**Why Forward Deployed Engineers need this:** The value of a Forward Deployed Engineer (FDE) engagement usually shows up where your system meets the customer's: their CRM, ERP, ticketing tool, identity provider and internal APIs. Integration work decides whether users adopt what you build. It is also where most production failures happen: expired tokens, rate limits, duplicate events, undocumented fields. This layer teaches you to build services and integrations that survive real enterprise systems.

#### What you will be able to do

- Build a typed, documented backend service with FastAPI (or Node.js) and deploy it.
- Integrate with REST, GraphQL and webhook-based systems reliably.
- Implement and debug OAuth 2.0, OpenID Connect, SAML SSO and API-key authentication.
- Design integrations that handle retries, rate limits, idempotency and partial failure.
- Use queues and background jobs for work that should not block a request.
- Find your way around common enterprise systems such as Salesforce, SAP, ServiceNow, Workday and SharePoint.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| API design | REST resources, HTTP verbs, status codes, pagination, versioning, OpenAPI | Must |
| Backend frameworks | FastAPI, pydantic, dependency injection, Express or NestJS on Node | Must |
| Authentication | API keys, OAuth 2.0 (client credentials, authorization code + PKCE), OIDC, JWT, SAML, SSO, SCIM | Must |
| Authorization | RBAC, ABAC, scopes, least privilege, service accounts | Must |
| Webhooks | signature verification, retries, replay, ordering, dead-letter handling | Must |
| Reliability patterns | timeouts, retries with exponential backoff and jitter, idempotency keys, circuit breakers | Must |
| Rate limits | 429 handling, Retry-After, token buckets, batching, bulk APIs | Must |
| Queues and jobs | SQS, Pub/Sub, RabbitMQ, Kafka basics, Celery, Temporal; at-least-once delivery | Should |
| GraphQL | queries, mutations, schema introspection, N+1 problem | Should |
| Enterprise systems | Salesforce, SAP, ServiceNow, Workday, SharePoint/Microsoft Graph, Zoho, Tally | Should |
| Caching | HTTP caching, Redis, cache invalidation, TTLs | Should |
| File and legacy integrations | SFTP drops, CSV feeds, SOAP/XML, EDI basics, database replication | Bonus |

#### Free resources

- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/): the best way to learn modern Python API design.
- [FastAPI on GitHub](https://github.com/fastapi/fastapi): source and examples.
- [OAuth 2.0](https://oauth.net/2/): the specs and grant types, explained.
- [MDN: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP): status codes, headers and caching.
- [Temporal](https://github.com/temporalio/temporal): durable workflow engine for long-running, multi-step integrations.
- [System Design Primer](https://github.com/donnemartin/system-design-primer): queues, caching and reliability patterns.

---
[← L2 · Data & SQL](#l2--data--sql) · [All layers](#the-roadmap-layer-by-layer) · [L4 · Cloud, DevOps & Deployment →](#l4--cloud-devops--deployment)

#### Checkpoint: you're ready when

- [ ] You can design a small REST API with consistent errors, pagination and versioning.
- [ ] You can explain when to use client credentials, authorization code + PKCE, OIDC and SAML.
- [ ] Every outbound call you write has a timeout and a deliberate retry policy.
- [ ] You can make a POST endpoint safe to retry and prove it with a test.
- [ ] You handle webhooks with signature checks, fast acknowledgement, deduplication and replay.
- [ ] You can describe how to get data in and out of at least three enterprise systems.

### L4 · Cloud, DevOps & Deployment

> Layer 4 of 10 · Time: ~2 weeks · Level: Core

**Why Forward Deployed Engineers need this:** A product engineer deploys to their own company's cloud. A Forward Deployed Engineer (FDE) often deploys into the customer's: their AWS, Azure or GCP account, their VPC, their Kubernetes cluster, sometimes an on-premises data centre with no internet access. You will not control the network, the IAM policies or the change process. This layer teaches you to package, deploy and operate software in environments you do not own.

#### What you will be able to do

- Package any service as a small, secure container image.
- Deploy to Kubernetes with manifests or Helm, and debug a pod that will not start.
- Write Terraform for repeatable infrastructure in a customer's cloud account.
- Build a CI/CD pipeline that tests, scans and deploys.
- Explain and debug VPCs, subnets, security groups, DNS, TLS and private endpoints.
- Plan a deployment into a VPC-only or air-gapped environment.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Containers | Dockerfile, multi-stage builds, slim base images, non-root user, image scanning, registries | Must |
| Kubernetes basics | Pods, Deployments, Services, Ingress, ConfigMaps, Secrets, probes, resource limits, kubectl | Must |
| Helm | charts, values files, templating, releases, rollback | Should |
| Infrastructure as code | Terraform: providers, state, modules, plan/apply, remote state, drift | Must |
| Cloud fundamentals | AWS, Azure, GCP: IAM, compute, storage, managed databases, regions | Must |
| Cloud networking | VPC/VNet, subnets, route tables, NAT, security groups, private endpoints, peering, VPN | Must |
| DNS and TLS | records, private zones, certificates, mTLS, corporate CAs | Must |
| CI/CD | GitHub Actions, GitLab CI, Azure DevOps; build, test, scan, deploy, environments | Must |
| Secrets management | AWS Secrets Manager, Azure Key Vault, GCP Secret Manager, HashiCorp Vault, sealed secrets | Must |
| Observability basics | structured logs, metrics, traces, OpenTelemetry, dashboards, alerts | Should |
| Deployment models | multi-tenant SaaS, single-tenant, customer VPC, on-prem, air-gapped | Must |
| GPU and model serving | GPU node pools, vLLM, Ollama, quantisation basics, autoscaling | Bonus |

#### Free resources

- [Docker: Get started](https://docs.docker.com/get-started/): official introduction to images and containers.
- [Kubernetes basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/): the official interactive tutorial.
- [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials): official guides per cloud provider.
- [Kubernetes the Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way): how a cluster really works, step by step.
- [DevOps exercises](https://github.com/bregman-arie/devops-exercises): hundreds of practice questions across Linux, networking, cloud and Kubernetes.
- [OpenTelemetry documentation](https://opentelemetry.io/docs/): vendor-neutral logs, metrics and traces.
- [The Twelve-Factor App](https://12factor.net/): principles for config, dependencies and deployability.

---
[← L3 · Backend, APIs & Integrations](#l3--backend-apis--integrations) · [All layers](#the-roadmap-layer-by-layer) · [L5 · LLM & GenAI Engineering →](#l5--llm--genai-engineering)

#### Checkpoint: you're ready when

- [ ] Your images are small, non-root, scanned and free of secrets.
- [ ] You can debug `ImagePullBackOff`, `CrashLoopBackOff` and `OOMKilled` from kubectl output alone.
- [ ] You can stand up and tear down an environment with Terraform, with remote state.
- [ ] You can explain a request's network path through subnets, security groups, NAT, proxies and private endpoints.
- [ ] Your CI pipeline tests, scans and deploys without long-lived cloud keys.
- [ ] You can list what changes when a customer says "it must run air-gapped".

### L5 · LLM & GenAI Engineering

> Layer 5 of 10 · Time: ~3 weeks · Level: Core

**Why Forward Deployed Engineers need this:** In AI companies, the Forward Deployed Engineer (FDE) is the person who turns a model into a system that works on one customer's data, inside one customer's process, at a cost and latency they accept. That is what "AI FDE engineer" means in practice. You need to understand how large language models (LLMs) behave, choose the right model, engineer prompts and context, build retrieval-augmented generation (RAG) on messy enterprise documents, and know when fine-tuning is worth it.

#### What you will be able to do

- Explain tokens, context windows, sampling and why LLMs hallucinate, in plain language for a customer.
- Choose a model for a use case by weighing quality, latency, cost, data residency and deployment limits.
- Write prompts and assemble context that produce consistent, structured, testable outputs.
- Build a RAG pipeline: ingestion, chunking, embeddings, hybrid search, reranking and grounded answers with citations.
- Control cost and latency with caching, batching, streaming and model routing.
- Decide between prompting, RAG and fine-tuning, and justify the choice.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| How LLMs work | tokens, tokenisers, transformers, attention (intuition), context window, next-token prediction | Must |
| Sampling | temperature, top-p, max tokens, stop sequences, determinism limits | Must |
| Model landscape | frontier APIs (Claude, GPT, Gemini), open-weight models (Llama, Mistral, Qwen, Gemma), small vs large, multimodal | Must |
| Model selection | quality vs latency vs cost, context length, data residency, self-hosting, licences | Must |
| Prompt engineering | system prompts, instructions, few-shot examples, XML/markdown structure, chain of thought, prompt templates | Must |
| Context engineering | what goes into the context window, ordering, summarisation, memory, token budgets | Must |
| Structured outputs | JSON mode, tool/function schemas, pydantic validation, retries on invalid output | Must |
| Embeddings | embedding models, cosine similarity, dimensions, multilingual embeddings | Must |
| RAG | parsing, chunking, metadata, vector search, BM25, hybrid search, reranking, citations | Must |
| Vector stores | pgvector, Chroma, managed vector databases, indexes (HNSW), filtering | Should |
| Cost and latency | token pricing, prompt caching, batching, streaming, model routing, rate limits | Must |
| Fine-tuning | supervised fine-tuning, LoRA, when it helps, data needs, evaluation | Should |
| Multimodal | images, PDFs and scanned documents as input, speech-to-text, text-to-speech | Should |
| Self-hosted inference | vLLM, Ollama, quantisation, GPU memory basics | Bonus |

#### Free resources

- [Anthropic courses](https://github.com/anthropics/courses): prompt engineering, tool use and RAG with hands-on notebooks.
- [Claude cookbooks](https://github.com/anthropics/claude-cookbooks): working recipes for RAG, extraction, tool use and more.
- [OpenAI Cookbook](https://github.com/openai/openai-cookbook): examples across embeddings, retrieval and structured outputs.
- [Prompt Engineering Guide](https://github.com/dair-ai/Prompt-Engineering-Guide): broad, well-maintained reference on prompting techniques.
- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques): runnable notebooks for chunking, hybrid search, reranking and more.
- [LLM course](https://github.com/mlabonne/llm-course): roadmap and notebooks covering LLM fundamentals and fine-tuning.
- [pgvector](https://github.com/pgvector/pgvector): vector similarity search inside Postgres.

---
[← L4 · Cloud, DevOps & Deployment](#l4--cloud-devops--deployment) · [All layers](#the-roadmap-layer-by-layer) · [L6 · Agents, Tools & MCP →](#l6--agents-tools--mcp)

#### Checkpoint: you're ready when

- [ ] You can explain context windows, tokens, temperature and hallucinations to a non-technical sponsor.
- [ ] You can choose a model for a use case and defend it with measured quality, latency and cost.
- [ ] Your prompts are versioned, structured and tested against an eval set.
- [ ] Your LLM outputs that feed other systems are schema-validated, with a fallback path.
- [ ] You can build hybrid retrieval with reranking and permission filters, and measure retrieval separately from generation.
- [ ] You can estimate the monthly cost of an LLM feature and name three ways to reduce it.
- [ ] You can explain when fine-tuning is worth it and when it is not.

### L6 · Agents, Tools & MCP

> Layer 6 of 10 · Time: ~3 weeks · Level: Core

**Why Forward Deployed Engineers need this:** Most AI work for customers today is no longer "chat with a PDF". Customers want the model to *do things* inside their systems: create the ticket, update the CRM record, run the SQL, draft the refund. A Forward Deployed Engineer (FDE) is the person who wires a model safely into those systems, decides where an agent is worth the risk, and puts a human approval step exactly where the customer needs one.

#### What you will be able to do

- Expose any internal API to a model as a well-described tool, and run the tool-calling loop by hand without a framework.
- Decide between a fixed workflow and an autonomous agent for a given customer problem, and defend the choice to a sceptical CTO.
- Build and ship a Model Context Protocol (MCP) server that gives Claude, ChatGPT or an IDE access to a customer system.
- Use an agent SDK (Claude Agent SDK, OpenAI Agents SDK) or a graph framework (LangGraph) when the hand-rolled loop is no longer enough.
- Add approval gates, memory and limits so an agent cannot spend money, delete data or email a customer without the right person saying yes.
- Prototype a voice agent that books, reschedules or qualifies over a phone call.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Tool / function calling | JSON Schema, tool descriptions, `tool_use` / `tool_result`, parallel tool calls, tool choice | Must |
| The agent loop | observe-think-act, stop conditions, max turns, token and cost budgets | Must |
| Workflows vs agents | prompt chaining, routing, parallelisation, orchestrator-workers, evaluator-optimiser | Must |
| MCP fundamentals | hosts, clients, servers, tools, resources, prompts, capability negotiation | Must |
| MCP transports and auth | stdio, Streamable HTTP, OAuth 2.1 for remote servers, MCP Inspector | Must |
| Agent SDKs | Claude Agent SDK, Claude Code, OpenAI Agents SDK, handoffs, guardrails | Should |
| Graph orchestration | LangGraph state graphs, checkpoints, interrupts, retries | Should |
| Multi-agent patterns | supervisor, handoff, specialist sub-agents, shared state | Should |
| Human-in-the-loop | approval queues, risk tiers, dry-run mode, undo | Must |
| Memory | conversation state, summaries, long-term stores, per-user scoping | Should |
| Durable execution | idempotent tools, retries, resumable runs, Temporal-style workflows | Bonus |
| Voice agents | STT → LLM → TTS pipeline, turn-taking, barge-in, latency budget, Pipecat, LiveKit Agents | Bonus |

#### Free resources

- [Model Context Protocol documentation](https://modelcontextprotocol.io/) and the [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk), [TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk), [reference servers](https://github.com/modelcontextprotocol/servers) and [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
- [Claude documentation](https://docs.claude.com/): tool use, Claude Code and the Agent SDK; [Claude Agent SDK for Python](https://github.com/anthropics/claude-agent-sdk-python)
- [Anthropic courses](https://github.com/anthropics/courses), including tool use
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [Microsoft: AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) and [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners)
- Voice: [Pipecat](https://github.com/pipecat-ai/pipecat) and [LiveKit Agents](https://github.com/livekit/agents)

---
[← L5 · LLM & GenAI Engineering](#l5--llm--genai-engineering) · [All layers](#the-roadmap-layer-by-layer) · [L7 · Evals, Observability & Reliability →](#l7--evals-observability--reliability)

#### Checkpoint: you're ready when

- [ ] You can write the tool-calling loop from memory and explain each message the model sends and receives.
- [ ] You can explain, with a customer example, why a workflow beat an agent, and one case where an agent was the right call.
- [ ] You have shipped an MCP server, tested it in MCP Inspector, and used it from at least one host.
- [ ] You can describe MCP hosts, clients, servers, tools, resources and prompts, and when to use stdio vs Streamable HTTP.
- [ ] Every write action in your agent has a risk tier, a log line with user identity, and an approval or undo path.
- [ ] You have set turn, tool-call and cost limits and seen them trigger.
- [ ] You can read an agent built with LangGraph or the OpenAI Agents SDK and find where state, tools and handoffs live.

### L7 · Evals, Observability & Reliability

> Layer 7 of 10 · Time: ~2 weeks · Level: Core

**Why Forward Deployed Engineers need this:** A demo convinces a customer to start. Evidence convinces them to go live. The Forward Deployed Engineer (FDE) who can say "on your 400 real tickets, the system is right 91% of the time, here are the 36 failures grouped by cause, and here is what we changed this week" wins the production contract. Evals, tracing and reliability engineering are how you prove value and keep it once real users arrive.

#### What you will be able to do

- Turn a vague customer goal ("answers should be good") into a written, measurable eval plan with an agreed pass bar.
- Build a golden dataset from real customer data and keep it growing from production failures.
- Score outputs with code checks, LLM-as-judge rubrics and human review, and know when each one lies to you.
- Trace every LLM call, tool call and retrieval step, and find the cause of a bad answer in minutes.
- Design fallbacks, timeouts, retries and guardrails so the system degrades gracefully instead of failing loudly.
- Run an incident end to end and write a blameless postmortem the customer trusts.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Eval design | success criteria, eval plan, pass bar, offline vs online evals | Must |
| Datasets | golden set, edge cases, adversarial cases, data splits, labelling guidelines | Must |
| Code-based graders | exact match, regex, JSON schema validation, SQL result match, unit tests | Must |
| Model-based graders | LLM-as-judge, rubrics, pairwise comparison, judge calibration | Must |
| RAG evaluation | retrieval recall@k, context relevance, faithfulness / groundedness, answer relevance | Must |
| Agent evaluation | task success, tool-call accuracy, steps-to-success, cost per task | Should |
| Regression testing | evals in CI, prompt and model version pinning, eval dashboards | Must |
| Tracing | spans, traces, OpenTelemetry, Langfuse, Arize Phoenix | Must |
| Production monitoring | latency p50/p95, error rate, cost per request, user feedback, drift | Must |
| Guardrails | input/output validation, refusal handling, topic limits, Guardrails AI, NeMo Guardrails | Should |
| Reliability patterns | timeouts, retries with backoff, fallbacks, circuit breakers, caching, rate limits | Must |
| Incident response | SLOs, on-call, runbooks, blameless postmortems | Should |

#### Free resources

- [promptfoo](https://github.com/promptfoo/promptfoo) and [DeepEval](https://github.com/confident-ai/deepeval) for eval suites in CI
- [Ragas](https://github.com/explodinggradients/ragas) for RAG metrics
- [Langfuse](https://github.com/langfuse/langfuse) and [Arize Phoenix](https://github.com/Arize-ai/phoenix) for tracing and evals
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [Claude documentation](https://docs.claude.com/): defining success criteria and building evals
- [Google SRE books](https://sre.google/books/), free online, for SLOs, incident response and postmortems

---
[← L6 · Agents, Tools & MCP](#l6--agents-tools--mcp) · [All layers](#the-roadmap-layer-by-layer) · [L8 · Security, Privacy & Compliance →](#l8--security-privacy--compliance)

#### Checkpoint: you're ready when

- [ ] You can turn "make it accurate" into a written eval plan with a pass bar the customer signs.
- [ ] You have a versioned golden dataset with common, edge, adversarial and should-refuse cases.
- [ ] You have calibrated an LLM judge against human labels and can state the agreement rate.
- [ ] You measure RAG retrieval and generation separately.
- [ ] Your evals run automatically on every prompt or model change.
- [ ] You can open a trace and explain why a specific answer was wrong.
- [ ] Your system has timeouts, retries, a fallback and cost limits, and you have tested each.

### L8 · Security, Privacy & Compliance

> Layer 8 of 10 · Time: ~1.5 weeks · Level: Core

**Why Forward Deployed Engineers need this:** In enterprise deals, the security review is often the longest step between "great pilot" and "signed contract". A Forward Deployed Engineer (FDE) sits across the table from the customer's CISO, data protection officer and compliance team. If you can explain exactly where data flows, who can see it, how prompt injection is contained and how the design meets their obligations, projects move. If you cannot, they stall for months, however good the model is.

#### What you will be able to do

- Draw a data-flow diagram of an AI system and mark every place customer data is stored, sent or logged.
- Threat-model an LLM application against the OWASP Top 10 for LLM Applications and design mitigations.
- Contain prompt injection in RAG and agent systems with architecture, not just prompt wording.
- Detect and redact personal data, enforce access control per user, and manage secrets properly.
- Speak the language of SOC 2, ISO 27001, GDPR, HIPAA and India's DPDP Act 2023 well enough to answer a security questionnaire and know when to call in the customer's legal team.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Threat modelling | data-flow diagrams, trust boundaries, STRIDE, attack surface | Must |
| OWASP LLM Top 10 | prompt injection, sensitive info disclosure, excessive agency, improper output handling | Must |
| Prompt injection defence | direct vs indirect injection, privilege separation, tool scoping, output validation | Must |
| Data protection | PII detection, redaction, masking, tokenisation, Microsoft Presidio | Must |
| Access control | RBAC, ABAC, row-level security, document-level permissions in RAG, least privilege | Must |
| Identity | SSO, SAML, OIDC, OAuth scopes, service accounts, per-user tokens | Must |
| Secrets management | vaults, KMS, rotation, no secrets in prompts, code or logs | Must |
| Logging and audit | audit trails, tamper-evident logs, retention, log redaction | Should |
| Data residency and model hosting | region pinning, zero data retention options, VPC/private endpoints, self-hosted models | Should |
| Compliance frameworks | SOC 2 (Type I/II), ISO 27001, GDPR, HIPAA, PCI DSS, India DPDP Act 2023 | Should |
| Security questionnaires | CAIQ-style questionnaires, vendor risk reviews, DPAs, sub-processor lists | Should |
| Supply chain | dependency pinning, model provenance, scanning, SBOM | Bonus |

#### Free resources

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) and its [GitHub project](https://github.com/OWASP/www-project-top-10-for-large-language-model-applications)
- [Microsoft Presidio](https://github.com/microsoft/presidio) for PII detection and anonymisation
- [OAuth 2.0](https://oauth.net/2/) overview and specifications
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) and [Guardrails AI](https://github.com/guardrails-ai/guardrails)
- [MeitY](https://www.meity.gov.in/), the ministry that publishes India's DPDP Act and Rules
- [Claude documentation](https://docs.claude.com/): guidance on reducing prompt injection and building safeguards

---
[← L7 · Evals, Observability & Reliability](#l7--evals-observability--reliability) · [All layers](#the-roadmap-layer-by-layer) · [L9 · Customer Discovery & Consulting →](#l9--customer-discovery--consulting)

#### Checkpoint: you're ready when

- [ ] You can draw a data-flow diagram of your system with trust boundaries in under 15 minutes.
- [ ] You can name the OWASP LLM risks and give a mitigation for each.
- [ ] You can explain why prompt wording alone cannot stop prompt injection, and what does limit its impact.
- [ ] Your RAG system filters results by the requesting user's permissions, and you have a test that proves it.
- [ ] Personal data is redacted before it reaches logs and traces.
- [ ] No secret appears in your code, prompts or logs, and you know how they are rotated.
- [ ] You can explain SOC 2 Type I vs Type II, what a BAA and a DPA are, and the core ideas of India's DPDP Act.

### L9 · Customer Discovery & Consulting

> Layer 9 of 10 · Time: 2 weeks focused, then ongoing · Level: Core (the differentiator)

**Why Forward Deployed Engineers need this:** This layer is what makes a Forward Deployed Engineer (FDE) different from an AI engineer. Both can build a RAG pipeline. The FDE can walk into a room of people who disagree about what they want, find the problem worth solving, scope something that ships in four weeks, and keep a senior executive, a sceptical IT team and frustrated end users all on side while doing it. Hiring managers at companies that pioneered the role, such as Palantir, and at AI labs hiring FDEs today consistently test for this judgement as hard as for coding.

#### What you will be able to do

- Run a discovery session that turns "we want AI" into a specific, measurable problem with an owner.
- Map stakeholders, understand what each one needs to say yes, and find your champion.
- Write a one-page scope that the customer signs, with success criteria, out-of-scope items and risks.
- Give demos that use the customer's own data and workflow, and land the next step.
- Estimate value in the customer's terms (hours, rupees or dollars, risk) without overpromising.
- Say no, renegotiate scope and deliver bad news early, while keeping trust.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Discovery | open questions, current-state walkthrough, workflow shadowing, "show me", root cause | Must |
| Problem framing | jobs to be done, problem statements, 5 whys, finding the real constraint | Must |
| Stakeholder mapping | economic buyer, champion, end users, IT/security, blockers, influence vs interest | Must |
| Scoping | MVP, success criteria, out-of-scope list, assumptions, dependencies, timelines | Must |
| Technical writing | one-pagers, design docs, decision memos, BLUF, weekly updates | Must |
| Demos | demo with their data, story structure, handling live failure, next-step close | Must |
| Value and ROI | baseline metrics, time saved, cost avoided, risk reduced, payback | Should |
| Expectation management | under-promise, explicit trade-offs, change requests, saying no | Must |
| Executive communication | 3-sentence updates, options with recommendation, escalation | Should |
| Facilitation | running workshops, whiteboarding, getting decisions in the room | Should |
| Working on-site | customer culture, hierarchy, time zones, building relationships | Should |

#### Free resources

- [Discovery call guide](#field-playbooks), [scoping template](#field-playbooks) and [weekly update template](#field-playbooks) in this repo
- [Customer role-play scenarios](#95-fde-interview-questions) to practise with a partner
- [Claude documentation](https://docs.claude.com/): use-case guides and success-criteria guidance are useful for scoping AI projects
- [Google SRE books](https://sre.google/books/), free online, for writing clear postmortems and service expectations with customers

---
[← L8 · Security, Privacy & Compliance](#l8--security-privacy--compliance) · [All layers](#the-roadmap-layer-by-layer) · [L10 · Delivery & Product Sense →](#l10--delivery--product-sense)

#### Checkpoint: you're ready when

- [ ] You can run a 30-minute discovery call and leave with a measurable problem statement and baseline.
- [ ] You can produce a stakeholder map and name the champion and likely blockers.
- [ ] You have written a one-page scope with success criteria and an explicit out-of-scope list.
- [ ] Your written updates lead with the bottom line and contain numbers, risks and asks.
- [ ] You have given a demo built on realistic data and closed with a concrete next step.
- [ ] You can build a conservative value estimate from customer-provided numbers.
- [ ] You can turn a scope-creep request into a written trade-off decision.

### L10 · Delivery & Product Sense

> Layer 10 of 10 · Time: ~1 week focused, then ongoing · Level: Core (the differentiator)

**Why Forward Deployed Engineers need this:** Most AI pilots never reach production. The Forward Deployed Engineer (FDE) is measured on the ones that do, and on whether people still use them three months later. That takes more than code: a path from proof of concept to production with clear gates, a plan for how people will change the way they work, a clean handoff, and the product sense to turn what you learn in the field into features your own company can sell to the next hundred customers.

#### What you will be able to do

- Run an engagement through POC, pilot and production, with written exit criteria at each gate.
- Plan adoption and change management so the system is actually used, and measure that it is.
- Hand over a deployment that the customer's team can operate without you.
- Spot patterns across customers and write product feedback that engineering teams act on.
- Decide what to build as reusable components and what to leave as customer-specific glue.

#### Skill map

| Skill | What to learn (keywords) | Priority |
| --- | --- | --- |
| Engagement lifecycle | discovery, POC, pilot, production, expansion, exit criteria | Must |
| Delivery planning | milestones, critical path, dependencies, risk log, weekly cadence | Must |
| Go-live readiness | readiness checklist, rollback plan, feature flags, staged rollout | Must |
| Adoption | training, champions, in-workflow placement, usage metrics, feedback loops | Must |
| Change management | process redesign, role impact, communication plan, resistance | Should |
| Handoff and knowledge transfer | runbooks, architecture docs, on-call handover, ownership | Must |
| Field-to-product feedback | pattern spotting, evidence-backed requests, prioritisation | Must |
| Reuse and productisation | reusable connectors, templates, "third time, productise" | Should |
| Commercial awareness | expansion, renewal signals, cost to serve, unpaid custom work | Should |
| Prioritisation | impact vs effort, reversible vs irreversible decisions | Should |

#### Free resources

- [POC plan](#field-playbooks), [deployment readiness checklist](#field-playbooks) and [handoff runbook](#field-playbooks) templates in this repo
- [The Twelve-Factor App](https://12factor.net/) for building services others can operate
- [Google SRE books](https://sre.google/books/), free online, for launch reviews, SLOs and operational handoff
- [Claude documentation](https://docs.claude.com/): guidance on testing and deploying LLM applications

---
[← L9 · Customer Discovery & Consulting](#l9--customer-discovery--consulting) · [All layers](#the-roadmap-layer-by-layer) · [Projects →](fde-portfolio-projects.md)

#### Checkpoint: you're ready when

- [ ] You can explain the POC, pilot and production gates and write exit criteria for each.
- [ ] You can identify the critical path of an engagement and start the slow dependencies early.
- [ ] You have a tested rollback plan and a staged rollout plan for a project.
- [ ] You define adoption metrics and can explain how you would raise low adoption.
- [ ] Someone else has deployed and operated your project using only your runbook.
- [ ] You have written at least one evidence-backed product feedback request.
- [ ] You can explain when to build customer-specific glue and when to push for a reusable component.

## Field playbooks

Writing is half of a Forward Deployed Engineer's (FDE) job. The code gets the system working. The documents get the customer to agree on what "working" means, trust you while you build it and run it after you leave. Most engineers have never seen these documents, because they live in customers' shared drives, not on GitHub.

| Stage | Template | Use it to | Typical length |
| --- | --- | --- | --- |
| Discover | [Discovery call guide](#field-playbooks) | Run the first 2-3 customer conversations and learn what actually hurts | 1 page of notes per call |
| Scope | [Scoping doc](#field-playbooks) | Agree the problem, users, success metrics and boundaries before building | 2-4 pages |
| Prove | [POC plan](#field-playbooks) | Plan a 2-4 week proof of concept with a clear go/no-go | 1-2 pages |
| Measure | [Eval plan](#field-playbooks) | Define how quality is measured, with thresholds the customer accepts | 2-3 pages |
| Communicate | [Weekly customer update](#field-playbooks) | Keep sponsors informed and surface risks early | Half a page |
| Ship | [Deployment readiness checklist](#field-playbooks) | Confirm security, ops, data and support are ready before go-live | Checklist |
| Hand off | [Handoff runbook](#field-playbooks) | Let the customer's team deploy, monitor and fix the system without you | 3-6 pages |
| Learn | [Incident postmortem](#field-playbooks) | Learn from failures without blame and prevent repeats | 1-2 pages |

#### How FDEs use these in practice

**Lifecycle at a glance:**

```
Discovery calls → Scoping doc (signed off) → POC plan → Build + Eval plan → Go/no-go
      → Pilot (weekly updates) → Readiness review → Production → Handoff runbook
      → (Incidents → Postmortems) → Product feedback to your own team
```

1. **Write before you build.** The scoping doc and eval plan are written in week 1, not after the demo. They are your protection when the goalposts move.
2. **Get sign-off in writing.** An email reply saying "agreed" to a scoping doc is worth more than a meeting where everyone nodded.
3. **Metrics come from the customer.** Ask what number their boss looks at. Make your success metric move that number, or explain clearly why it can't.
4. **Updates are for surfacing risk.** A weekly update that is always green is not trusted. Report amber early, with a plan.
5. **Hand off from day one.** Write the runbook as you build. Hand it off section by section, not in a rush during the final week.
6. **Close the loop with your product team.** Every engagement should produce a short note on what was custom and what the product should absorb. This is how FDE work makes the product better.

## 95 FDE interview questions

The questions that come up again and again in Forward Deployed Engineer interviews, grouped by topic. Answer each one out loud before you move on.

#### 1. Role and motivation

1. What is a Forward Deployed Engineer, in your own words?
2. Why do you want to be an FDE rather than a product software engineer?
3. What do you think the hardest part of the FDE role is?
4. How would you explain "FDE" to a non-technical family member?
5. What do you know about our product and our customers?
6. How do you feel about travel and working from customer sites?
7. Where do you see yourself after three years as an FDE?
8. What is the difference between an FDE and a solutions engineer?

#### 2. Coding and debugging

9. You get a 2 GB CSV from a customer and your script runs out of memory. What do you do?
10. Write a function that calls a flaky API and retries safely.
11. A customer says your integration "randomly fails". How do you debug it?
12. How do you get productive in a large codebase you have never seen?
13. Parse dates from a column that mixes `12/01/2026`, `2026-01-12` and `12 Jan 26`.
14. When would you write a quick script and when would you build a proper service?
15. How do you write tests when you do not fully understand the business rules yet?
16. How do you use AI coding assistants on customer projects?
17. Find and fix the bug: a function that deduplicates customers by email still lets duplicates through.

#### 3. Data and SQL

18. Write a query to find each customer's most recent order.
19. The customer's numbers in your dashboard do not match their finance report. What do you do?
20. What is the difference between ETL and ELT, and when would you choose each?
21. How would you check data quality before building on it?
22. Explain slowly changing dimensions with an example.
23. A query that was fast is now slow. How do you investigate?
24. How do you join two customer lists that have no shared ID?
25. What would you put in a data model for a support ticket analytics product?

#### 4. APIs and integrations

26. Design an integration that syncs records from a customer's CRM every 15 minutes.
27. Explain OAuth 2.0 authorization code flow to a junior engineer.
28. The customer has SSO with SAML and wants your app behind it. What do you need from them?
29. Webhooks or polling? When would you use each?
30. The customer's legacy system has no API. How do you get data out?
31. What does idempotency mean and why does it matter for integrations?
32. You are hitting a partner API's rate limit. What are your options?
33. How would you integrate with Salesforce, SAP or ServiceNow for the first time?

#### 5. Cloud and deployment

34. The customer requires everything to run inside their own AWS account. How do you deploy?
35. What changes when a deployment must be air-gapped?
36. Explain Docker and Kubernetes to a customer's IT manager in two minutes.
37. A deployment works in staging but fails in the customer's production. Where do you look?
38. How do you handle secrets in a customer deployment?
39. What would you monitor for a production integration?
40. How do you roll out a risky change to a customer's production system?

#### 6. LLMs and RAG

41. Explain how a large language model generates text.
42. How do you choose a model for a customer use case?
43. What is retrieval-augmented generation (RAG) and when is it the right choice?
44. A RAG system gives wrong answers. How do you find out why?
45. How would you chunk a set of insurance policy PDFs?
46. Fine-tuning, RAG or better prompting: how do you decide?
47. How do you get reliable structured output (JSON) from an LLM?
48. The customer says the LLM bill is too high. What do you do?
49. What is context engineering and why does it matter?
50. How do you handle a user asking a question your documents cannot answer?

#### 7. Agents and MCP

51. What is an AI agent, and when should you not build one?
52. Explain tool use (function calling).
53. What is the Model Context Protocol (MCP) and why would an FDE care?
54. How do you stop an agent from taking a harmful action?
55. An agent loops forever or makes 40 tool calls for a simple task. How do you fix it?
56. Design a voice agent for appointment booking at a clinic chain.
57. When would you use multiple agents instead of one?
58. How do you give an agent memory across sessions?

#### 8. Evals and reliability

59. How would you build an eval set for a customer's support assistant?
60. What is LLM-as-judge and what are its risks?
61. How do you prove to a customer that the AI system is good enough to go live?
62. A prompt change improved one case and broke three others. How do you prevent this?
63. What would you trace in an LLM application?
64. How do you handle the model provider having an outage?
65. What metrics would you put on an AI assistant dashboard for the customer's leadership?

#### 9. Security and compliance

66. What is prompt injection and how do you defend against it?
67. The customer's security team sends a 200-question security questionnaire. What do you do?
68. How do you keep PII out of LLM prompts and logs?
69. What does India's DPDP Act mean for an AI project at an Indian bank?
70. How do you design role-based access for a RAG system over company documents?
71. What should go in an audit log for an AI agent?
72. The customer asks whether their data will be used to train the model. How do you answer?

#### 10. Customer and communication

73. How do you run the first discovery call with a new customer?
74. The customer asks for a feature that is not on the roadmap. What do you do?
75. How do you explain a technical delay to a non-technical executive?
76. How do you decide what to build first in a new engagement?
77. How do you handle a customer champion who keeps changing requirements?
78. How do you write a good weekly update for a customer?
79. How do you give a demo that goes well?
80. How do you turn customer feedback into product changes?

#### 11. Behavioural (STAR)

81. Tell me about a time you shipped something under a tight deadline.
82. Tell me about a time you disagreed with a customer or a stakeholder.
83. Tell me about a time you were wrong.
84. Tell me about a time you learned a new domain or technology fast.
85. Tell me about a time you dealt with ambiguous requirements.
86. Tell me about a time something you built broke in production.
87. Tell me about a time you went beyond your role to help a user or customer.
88. Tell me about a time you had to say no.
89. Tell me about a time you worked with sales, product or another team to close a gap.
90. Tell me about a time you automated a painful manual process.
91. Tell me about a time you handled a stressful situation with a customer.
92. Tell me about a time you made a decision with incomplete data.
93. Tell me about a project you are most proud of.
94. Tell me about a time you mentored or unblocked someone.
95. Tell me about a time you balanced speed and quality.

## FDE career guide

Everything about the Forward Deployed Engineer (FDE) career after you have the skills: how the role compares with others, who hires FDEs, how pay works, the FDE market in India, how to present yourself and how to start strong.

### FDE vs other roles

"Is a Forward Deployed Engineer (FDE) just a solutions engineer with a new name?" No, although the roles overlap and titles vary a lot between companies. This page compares the FDE role with eight neighbouring roles so you can see where it sits and which one fits you.

### FDE in India

Interest in the Forward Deployed Engineer (FDE) role in India grew sharply through 2026. This page covers why demand is rising, where the work is, what the search data shows, the compliance context Indian FDEs need to know, and a 6-month plan for freshers and early-career engineers.

### Resume and portfolio

A Forward Deployed Engineer (FDE) resume has to prove two things in a few seconds: you can build real software, and you can make it work for real users. Most engineering resumes only prove the first. This guide shows how to prove both.

### Your first 90 days

You got the Forward Deployed Engineer (FDE) job. The first 90 days decide how much trust you earn from your team and your first customers. This plan covers what to learn, what to ship and what to avoid in each month.

## FDE FAQ

**Jump to:** The role · Skills · Jobs and career · India · This repo

---

### The role

#### What is a Forward Deployed Engineer?
A Forward Deployed Engineer (FDE) is a software engineer who works directly with customers to make a product work inside the customer's environment. FDEs find the real problem, write production code against the customer's data and systems, deploy it securely, measure the result, and bring what they learn back to the product team. Think of the role as a software engineer, a solutions architect and a consultant in one.

#### What is the full form of FDE?
FDE stands for **Forward Deployed Engineer**. Palantir, which created the role, uses the title **Forward Deployed Software Engineer (FDSE)**. "Forward deployed" is borrowed from military language: the engineer works at the front line, with the customer, not back at headquarters.

#### What does FDE mean in AI?
In AI companies, an FDE takes a model, agent platform or AI product from a promising demo to a production deployment for a specific customer. That means connecting it to the customer's data and tools, designing evals that prove it works, getting it through security review, and driving adoption. The rise of AI is the main reason FDE hiring grew so fast in 2025 and 2026.

#### What are the roles and responsibilities of an FDE?
- Run discovery with customer stakeholders and define the problem worth solving
- Scope the work: success metrics, data access, risks, timeline
- Build prototypes fast, then harden them for production
- Integrate with the customer's systems: databases, CRMs, ERPs, identity providers, internal APIs
- Deploy into the customer's cloud, VPC or on-prem environment
- Design evals and monitoring that prove the solution works
- Handle security, privacy and compliance requirements
- Train users, drive adoption, and hand off with a runbook
- Feed product gaps and reusable patterns back to the product and engineering teams

The detailed breakdown is in [L0 · What FDEs Actually Do](#l0--what-forward-deployed-engineers-actually-do).

#### How is an FDE different from a software engineer?
A product software engineer builds one product for many customers and is measured on that product. An FDE builds solutions with a few customers at a time and is measured on whether those customers succeed. FDEs switch context more often, work with messier data and older systems, spend more time with people, and need wider skills, from SQL to stakeholder management. [Full comparison](#fde-vs-other-roles).

#### How is an FDE different from a solutions engineer or sales engineer?
Solutions and sales engineers mainly support the sale: demos, technical answers, proofs of concept. FDEs mostly work after the sale and write production code that runs in the customer's environment. In practice the boundary varies by company. Some FDE teams also do pre-sales POCs.

#### How is an FDE different from an AI engineer?
An AI engineer builds AI features and systems, usually inside one product team. An FDE uses the same AI engineering skills (L5 to L8 in this roadmap) but applies them across customers and adds customer discovery and delivery (L9 and L10). Many AI engineers move into FDE roles by building those two layers.

#### Is the FDE role the same at Palantir, OpenAI and Anthropic?
The core idea is the same: engineers embedded with customers to make the product succeed. The details differ: how much travel, how much pre-sales, how much code goes back into the core product, and how teams are organised. Always read the specific job description and ask in interviews.

#### Do FDEs travel?
Often, but less than before. Many engagements are hybrid: on site for discovery, workshops and launches, and remote for the build. Travel varies a lot by company and customer.

### Skills and learning

#### What skills does an FDE need?
The [FDE Skill Stack](#the-roadmap-layer-by-layer) groups them into 11 layers:
1. **Engineering base:** Python, TypeScript, SQL, APIs, cloud, Docker, Kubernetes, CI/CD
2. **AI engineering:** LLMs, RAG, agents, tool use, MCP, evals, security
3. **Customer and delivery:** discovery, scoping, demos, writing, stakeholder management, rollout

#### Do I need machine learning or a PhD?
No. Most FDE work uses existing models through APIs. You need to choose models well, engineer context, build RAG and agents, and evaluate results. You rarely train models from scratch. Fine-tuning basics help (covered in [L5](#l5--llm--genai-engineering)).

#### Which programming language should I learn for FDE?
Python first: it is the language of data and AI tooling. Then TypeScript, because many customer apps, integrations and agent tools use it. SQL is mandatory. Bash is expected. See [L1](#l1--engineering-foundations).

#### Is there an FDE roadmap I can follow?
Yes. This repo is a complete FDE roadmap: [11 layers](#the-roadmap-layer-by-layer), [12 projects](fde-portfolio-projects.md), [field playbooks](#field-playbooks), a [16-week plan](#the-roadmap-layer-by-layer) and [interview prep](#95-fde-interview-questions).

#### Is there an official FDE certification or course?
There is no single industry-standard FDE certification. Useful options:
- Free learning material from AI labs, for example [Anthropic's courses](https://github.com/anthropics/courses) and the [OpenAI Cookbook](https://github.com/openai/openai-cookbook)
- Cloud certifications (AWS, Azure, GCP), which help with the deployment layer
- Structured FDE courses, if you want mentors, deadlines and feedback

Searches for "claude fde path" and "anthropic fde course" grew sharply in 2026 ([market data](#why-learn-this-now)). Whatever you choose, hiring managers care most about shipped, explainable projects.

#### How long does it take to become an FDE?
A working developer who follows the [16-week plan](#the-roadmap-layer-by-layer) can be interview-ready in about four months. From scratch, expect 6 to 9 months, mostly spent on L1 to L4.

#### What projects should I build for an FDE portfolio?
Projects that look like customer engagements, not tutorials. The [12 project briefs](fde-portfolio-projects.md) give you a customer, constraints and acceptance criteria. The single most impressive one is the [capstone](fde-portfolio-projects.md#p12--capstone-simulate-a-full-fde-engagement): a full engagement from discovery to handoff.

### Jobs and career

#### Which companies hire Forward Deployed Engineers?
Palantir pioneered the role. AI labs such as OpenAI and Anthropic, data and AI platforms such as Databricks and Scale AI, enterprise software companies such as Salesforce, and many AI-native startups have hired FDEs. Defence and government technology companies and Indian GCCs are building similar teams. Always check current openings on the company's careers page. [More detail](#fde-career-guide).

#### What job titles should I search for?
Forward Deployed Engineer, Forward Deployed Software Engineer, FDE, AI Deployment Engineer, Applied AI Engineer, Solutions Engineer (AI), Customer Engineer and Deployment Strategist (a related, less code-heavy role at some companies).

#### What is the salary of a Forward Deployed Engineer?
It varies widely by company, level, location and equity, so we do not publish one number. FDE pay is usually at or above product software engineer pay at the same company, because the role combines engineering depth with customer-facing work. Check current, self-reported data on [levels.fyi](https://www.levels.fyi/), Glassdoor and AmbitionBox (India), filtered by exact title, company and city. [How FDE compensation is structured](#fde-career-guide).

#### What do FDE interviews look like?
Usually: a recruiter screen, practical coding, a decomposition or case round ("a customer wants X, how would you approach it?"), system design with customer constraints, a customer role-play or communication round, and a hiring-manager round. [Full guide](#95-fde-interview-questions) and [90+ questions](#95-fde-interview-questions).

#### Is FDE a good career?
For engineers who enjoy variety, people and visible impact, yes. FDEs learn fast, see many industries, and build skills that lead to staff engineering, solutions architecture, product management or founding a company. The costs: context switching, travel and pressure from customer deadlines. [Compare roles](#fde-vs-other-roles).

#### What comes after FDE?
Common next steps: senior or lead FDE, FDE manager, solutions architect, product manager (FDEs know customer problems deeply), staff engineer on the core product, or founder.

### FDE in India

#### Is the FDE role growing in India?
Yes, fast. Google Trends shows search interest in "fde" in India rose about 25× between December 2025 and December 2026, and India ranks 3rd worldwide for interest in "forward deployed engineer". [See the data](#why-learn-this-now).

#### Which Indian cities have the most FDE demand?
Search interest is highest in Karnataka (Bengaluru) and Telangana (Hyderabad), followed by Tamil Nadu (Chennai), Maharashtra (Pune, Mumbai) and Haryana (Gurugram). These are the main hubs for AI companies and global capability centres. [FDE in India](#fde-in-india).

#### Can I work as an FDE from India for global companies?
Yes. Some global companies hire FDEs in India to serve Asia-Pacific or global customers, and some GCCs build FDE-style teams for their parent company's business units. Time zones and travel requirements vary by role.

#### Which Indian regulations should an FDE know?
The **Digital Personal Data Protection (DPDP) Act, 2023** is the main one for personal data, alongside sector rules (for example RBI guidelines for banks and NBFCs). FDEs do not need to be lawyers, but they must design for consent, purpose limitation and data minimisation. See [L8](#l8--security-privacy--compliance).

### About this repo

#### Who maintains this repo?
[Learnbay](https://www.learnbay.co), with contributions from the community. It is free and licensed under CC BY-SA 4.0.

#### How is this different from other FDE roadmaps?
Most FDE roadmaps are a single list of AI topics. This one covers the whole stack, including the non-AI foundations and the customer layers. It teaches each layer rather than only linking out, frames every project as a customer brief, and includes real field templates, an interview question bank, career guidance and market data.

#### How often is it updated?
Every quarter, plus fixes from contributors at any time. Watch the repo to get notified.

#### How can I contribute?
See CONTRIBUTING.md. Corrections from practising FDEs are especially welcome.

---
[← Back to the roadmap](#the-fde-skill-stack) · [Glossary →](#fde-glossary)

## FDE glossary

### Role and engagement

| Term | Meaning |
| --- | --- |
| **FDE** | Forward Deployed Engineer: a software engineer embedded with customers to make a product work in their environment. |
| **FDSE** | Forward Deployed Software Engineer, Palantir's title for the role. |
| **Delta / Echo** | Palantir's informal names for its engineering-heavy forward deployed engineers (Deltas) and its customer- and mission-focused deployment strategists (Echoes). |
| **Deployment Strategist** | A related, less code-heavy role focused on the customer's problem, workflow and adoption. |
| **AI Deployment Engineer** | A title some companies use for FDE-style work on AI products. |
| **Applied AI Engineer** | An engineer who applies existing models to customer or product problems; overlaps heavily with FDE. |
| **Engagement** | A scoped piece of work with one customer, from discovery to handoff. |
| **Discovery** | The first phase: understanding the customer's problem, users, data and constraints. |
| **POC (proof of concept)** | A small, fast build that tests whether an approach can work. |
| **Pilot** | A limited rollout to real users with real data, to prove value before full production. |
| **Production** | The solution running for its intended users, with monitoring, support and ownership. |
| **Handoff** | Transferring ownership to the customer or another team, with documentation and a runbook. |
| **Champion** | The person inside the customer who wants the project to succeed and pushes it internally. |
| **Economic buyer** | The person who controls the budget and signs off on value. |
| **Time to value** | How long it takes the customer to see a measurable benefit. |
| **Land and expand** | Start with one use case, prove it, then grow into more teams and use cases. |

### Engineering foundations (L1)

| Term | Meaning |
| --- | --- |
| **Virtual environment** | An isolated set of Python packages per project (venv, uv). |
| **Type hints** | Annotations that make Python code easier to read and check with tools like mypy or pyright. |
| **Async / await** | Concurrency for I/O-heavy code: many API calls at once without threads. |
| **Idiomatic Git flow** | Small commits, feature branches, pull requests, rebase vs merge, clear messages. |
| **SSH** | Secure shell: how you reach remote and customer machines. |
| **Environment variable** | Configuration passed to a process at runtime, often used for secrets (carefully). |
| **HTTP status codes** | 2xx success, 4xx client error (401 auth, 403 forbidden, 404, 429 rate limited), 5xx server error. |
| **Unit / integration / end-to-end test** | Tests of one function, of components together, and of the whole user flow. |
| **Logging levels** | DEBUG, INFO, WARNING, ERROR: what to record and how loudly. |
| **Bisecting** | Finding the commit that introduced a bug by binary search (`git bisect`). |

### Data and SQL (L2)

| Term | Meaning |
| --- | --- |
| **ETL / ELT** | Extract-transform-load vs extract-load-transform (transform inside the warehouse). |
| **Data warehouse** | An analytics database such as BigQuery, Snowflake, Redshift or Databricks SQL. |
| **Lakehouse** | Data-lake storage with warehouse features (tables, transactions), e.g. Delta Lake or Iceberg. |
| **dbt** | A tool for SQL transformations with tests, documentation and lineage. |
| **Star schema** | Fact tables (events, transactions) joined to dimension tables (customers, products). |
| **CTE** | Common table expression: a named subquery (`WITH ... AS`) that makes SQL readable. |
| **Window function** | A calculation across related rows (`ROW_NUMBER`, running totals) without collapsing them. |
| **CDC** | Change data capture: streaming row-level changes out of a source database. |
| **Data quality checks** | Tests for nulls, duplicates, ranges and referential integrity. |
| **Idempotent load** | A load you can rerun without creating duplicates. |
| **Schema drift** | Source data changing shape without warning: a constant FDE headache. |

### Backend, APIs and integrations (L3)

| Term | Meaning |
| --- | --- |
| **REST** | Resource-based HTTP APIs using standard verbs. |
| **GraphQL** | A query language where the client asks for exactly the fields it needs. |
| **Webhook** | An HTTP callback a system sends when something happens. |
| **Idempotency key** | A unique key that makes repeated requests safe (no double charges or duplicate records). |
| **Exponential backoff** | Retrying with growing waits (plus jitter) after failures or rate limits. |
| **Dead-letter queue** | Where messages go after repeated failures, so they can be inspected and replayed. |
| **OAuth 2.0** | The standard for delegated authorisation (access tokens, scopes, refresh tokens). |
| **OIDC** | OpenID Connect: identity (who the user is) on top of OAuth 2.0. |
| **SAML / SSO** | Enterprise single sign-on, common with Okta, Microsoft Entra ID and others. |
| **SCIM** | A standard for provisioning and de-provisioning users across systems. |
| **Service account** | A non-human identity used by integrations. |
| **Rate limit** | A cap on requests per time window, usually signalled with HTTP 429. |
| **Pagination** | Fetching large result sets page by page (offset, cursor or keyset). |
| **ERP / CRM / ITSM** | Enterprise systems such as SAP (ERP), Salesforce (CRM) and ServiceNow (ITSM). |

### Cloud, DevOps and deployment (L4)

| Term | Meaning |
| --- | --- |
| **Container** | A packaged app with its dependencies (Docker image). |
| **Kubernetes** | A system that schedules and runs containers across machines. |
| **Helm chart** | A package that installs an app on Kubernetes. |
| **Terraform / IaC** | Infrastructure as code: declaring cloud resources in versioned files. |
| **VPC** | Virtual private cloud: an isolated network in a public cloud. |
| **Private endpoint / PrivateLink** | Reaching a service without traffic crossing the public internet. |
| **Egress** | Outbound network traffic; many customers restrict it. |
| **Air-gapped** | Fully isolated from the internet; everything ships in, nothing calls out. |
| **On-prem** | Running in the customer's own data centre. |
| **CI/CD** | Continuous integration and delivery: automated tests and deploys on every change. |
| **Blue-green / canary deploy** | Release strategies that reduce risk by switching or ramping traffic gradually. |
| **Secrets manager** | A vault for credentials (AWS Secrets Manager, HashiCorp Vault, Azure Key Vault). |
| **TLS / mTLS** | Encrypted connections; mutual TLS also authenticates the client. |
| **SLA / SLO / SLI** | Agreement, objective and indicator for reliability (e.g. 99.9% availability). |

### LLM and GenAI engineering (L5)

| Term | Meaning |
| --- | --- |
| **Token** | The unit LLMs read and write; pricing and limits are counted in tokens. |
| **Context window** | The maximum tokens a model can consider at once (prompt plus output). |
| **Temperature** | How random sampling is; low for extraction, higher for creative work. |
| **System prompt** | Instructions that set the model's role and rules for a conversation. |
| **Prompt engineering** | Writing instructions, examples and formats that get reliable outputs. |
| **Context engineering** | Deciding what information goes into the context window, in what order and form. |
| **Few-shot prompting** | Showing worked examples in the prompt. |
| **Structured output** | Forcing the model to return valid JSON matching a schema. |
| **Embedding** | A vector that represents meaning, used for semantic search. |
| **Vector database** | A store for embeddings with similarity search (pgvector, Chroma and others). |
| **RAG** | Retrieval-augmented generation: retrieve relevant documents, then answer using them. |
| **Chunking** | Splitting documents into retrievable pieces. |
| **Hybrid search** | Combining keyword (BM25) and vector search. |
| **Re-ranking** | A second model that reorders retrieved results by relevance. |
| **Hallucination** | A confident answer that is not supported by the sources or by facts. |
| **Grounding / citations** | Tying answers to retrieved sources the user can check. |
| **Fine-tuning** | Further training a model on your examples to change its behaviour. |
| **LoRA** | A cheap fine-tuning method that trains small adapter weights. |
| **Prompt caching** | Reusing a processed prompt prefix to cut cost and latency. |
| **Batch API** | Cheaper, slower asynchronous processing for bulk jobs. |
| **TTFT** | Time to first token: the latency users feel in streaming apps. |
| **Open-weight model** | A model whose weights you can download and self-host (e.g. served with vLLM or Ollama). |

### Agents, tools and MCP (L6)

| Term | Meaning |
| --- | --- |
| **Tool use / function calling** | The model asks your code to run a function and uses the result. |
| **Agent** | An LLM that decides its own next steps in a loop, using tools, until a goal is met. |
| **Workflow** | A fixed, code-defined sequence of LLM and tool steps; more predictable than an agent. |
| **Agent loop** | Think, act (call a tool), observe the result, repeat. |
| **MCP** | Model Context Protocol: an open standard for connecting AI apps to tools and data. |
| **MCP host / client / server** | The AI app, its connector to a server, and the program that exposes tools, resources and prompts. |
| **stdio vs streamable HTTP** | MCP transports: a local subprocess, or a remote server over HTTP. |
| **Agent SDK** | A framework for building agents (e.g. Claude Agent SDK, OpenAI Agents SDK). |
| **LangGraph** | A library for building agents and workflows as graphs with state. |
| **Multi-agent system** | Several agents with different roles working together; powerful and harder to debug. |
| **Human-in-the-loop** | A person approves or corrects risky steps before they run. |
| **Memory** | Information an agent keeps across steps or sessions. |
| **Voice agent** | An agent that listens and speaks (speech-to-text, LLM, text-to-speech) within a tight latency budget. |

### Evals, observability and reliability (L7)

| Term | Meaning |
| --- | --- |
| **Eval** | A repeatable test of an AI system's output quality. |
| **Golden dataset** | A curated set of inputs with expected outputs or grading notes. |
| **LLM-as-judge** | Using a model to grade outputs against a rubric. |
| **Regression eval** | Running evals on every change to catch quality drops. |
| **Precision / recall** | Of what was returned, how much was right; of what was right, how much was returned. |
| **Faithfulness** | Whether an answer is supported by its retrieved context. |
| **Tracing** | Recording each step of a request (prompts, tool calls, latency, cost). |
| **OpenTelemetry** | An open standard for traces, metrics and logs. |
| **Guardrails** | Checks on inputs and outputs that block or fix unsafe or invalid responses. |
| **Fallback** | What happens when the model or a tool fails: retry, a cheaper model, or a human. |
| **Drift** | Quality changing over time because data, users or models changed. |
| **Postmortem** | A blameless write-up of an incident and the fixes that follow. |

### Security, privacy and compliance (L8)

| Term | Meaning |
| --- | --- |
| **OWASP Top 10 for LLM Applications** | The best-known list of LLM security risks. |
| **Prompt injection** | Malicious instructions in user input or retrieved content that hijack the model. |
| **Indirect prompt injection** | Injection hidden in documents, web pages or emails the model reads. |
| **Data exfiltration** | Leaking sensitive data out through the model's outputs or tool calls. |
| **PII** | Personally identifiable information: names, phone numbers, Aadhaar, PAN and so on. |
| **Redaction / masking** | Removing or hiding sensitive data before it reaches a model or log. |
| **RBAC / ABAC** | Role-based and attribute-based access control. |
| **Least privilege** | Giving each user, service and tool only the access it needs. |
| **Audit log** | A tamper-evident record of who did what and when. |
| **Data residency** | Keeping data stored and processed in a required country or region. |
| **SOC 2** | A widely requested audit of a vendor's security controls. |
| **ISO 27001** | An international standard for information security management. |
| **GDPR** | The EU's data protection regulation. |
| **HIPAA** | US rules for protecting health information. |
| **DPDP Act** | India's Digital Personal Data Protection Act, 2023. |
| **DPA** | Data processing agreement between a customer and a vendor. |

### Customer and delivery (L9–L10)

| Term | Meaning |
| --- | --- |
| **Stakeholder map** | Who is involved, what each person cares about, and how much influence they have. |
| **Problem statement** | One clear paragraph: who has the problem, what it costs, what success looks like. |
| **Success metric** | The measurable number that proves the project worked. |
| **Scope creep** | Requirements growing without changes to time or budget. |
| **Statement of work (SOW)** | The contract describing deliverables, timeline and responsibilities. |
| **RACI** | Responsible, Accountable, Consulted, Informed: who does what. |
| **Executive readout** | A short presentation of results and next steps for senior leaders. |
| **Change management** | Helping people adopt a new way of working, not just a new tool. |
| **Adoption metrics** | Usage numbers that show whether people actually use the solution. |
| **Runbook** | Step-by-step operating instructions for a system, including what to do when it breaks. |
| **Product feedback loop** | Turning field lessons into product improvements and reusable components. |

---
Missing a term? Open an issue. · [← FAQ](#fde-faq) · [Back to the roadmap](#the-fde-skill-stack) · [Checklist →](#how-to-use-this-guide)

## How to use this guide

1. Read the [roadmap](#the-roadmap-layer-by-layer) and pick your track.
2. Work through one layer at a time. Do not move on until you can pass its checkpoint.
3. Build at least four of the [projects](fde-portfolio-projects.md), including one agent project and one deployment project.
4. Use the [playbooks](#field-playbooks) to write the documents an FDE writes on every engagement.
5. Practise the [interview questions](#95-fde-interview-questions) out loud.

## Contributing

Found an error, a better resource or a missing skill? Open an issue or a pull request. Practising FDEs: your field stories and corrections are the most valuable contribution of all.

## About

This roadmap is maintained by **[Learnbay](https://www.learnbay.co)** with input from engineers working in customer-facing AI roles. It is free and openly licensed, and it always will be. If you want a guided, mentor-led version with live projects, see Learnbay's [Forward Deployed Engineer course](https://www.learnbay.co/artificial-intelligence/forward-deployed-engineer-course).

**Licence:** content is CC BY-SA 4.0. Share and adapt it with attribution.

<p align="center"><sub>If this roadmap helps you, star it so more engineers can find it.</sub></p>
