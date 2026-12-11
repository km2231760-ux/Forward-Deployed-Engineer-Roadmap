# FDE Portfolio Projects: 12 Real Customer Briefs

[← Back to the roadmap](fde-skill-stack-roadmap.md) · [Interview questions →](fde-skill-stack-roadmap.md#95-fde-interview-questions)

Each project is written as a customer brief, the way an FDE receives work. Build them in order or pick the ones that match your track.

## P01 · Messy Data to a Clean Warehouse

> **Customer:** FMCG distributor, Tamil Nadu · **Layers:** [L1](fde-skill-stack-roadmap.md#l1--engineering-foundations), [L2](fde-skill-stack-roadmap.md#l2--data--sql) · **Difficulty:** Beginner · **Time:** about 1 week

### Customer and context

Sri Murugan Distributors (fictional) supplies biscuits, soaps and packaged foods to about 1,800 retail outlets across Coimbatore, Tiruppur and Erode. They run on Tally for accounting, Excel for sales-rep targets and a WhatsApp group for stock-outs. The owner's son has joined the business and wants dashboards and, later, demand forecasting. Before any of that, someone has to make the data usable.

### The problem

> "Every month-end my accountant exports sales from Tally, the reps send their own Excel sheets, and nobody's numbers match. The same shop appears five times with different spellings. I want one place where I can see sales by outlet, by product and by rep, and I want to trust it."

### What to build

**In scope**

1. An ingestion script that loads every raw file into a `raw` schema exactly as received, with file name and load timestamp.
2. A cleaning layer (`staging`) that standardises dates, amounts, units, SKU codes and outlet names.
3. Entity resolution for outlets: group spelling variants of the same shop (fuzzy matching on name + pincode + phone) into one `outlet_id`, with a review file for low-confidence matches.
4. A modelled layer (`marts`) with a star schema: `fct_sales`, `dim_outlet`, `dim_product`, `dim_rep`, `dim_date`.
5. A data-quality report generated on every run: row counts per stage, nulls, duplicates, rejected rows with reasons, and reconciliation of monthly totals against Tally.
6. Five business SQL views the owner asked for: sales by month, top 50 outlets, product mix by district, rep performance vs target, outlets with no orders in 60 days.

**Out of scope:** forecasting, live Tally integration (TDL or ODBC), a web app, user accounts.

### Skills practised

- [L1 · Engineering foundations](fde-skill-stack-roadmap.md#l1--engineering-foundations): Python scripting, Git, reproducible runs, a clean README.
- [L2 · Data and SQL](fde-skill-stack-roadmap.md#l2--data--sql): profiling, cleaning, entity resolution, dimensional modelling, dbt, data-quality checks, reconciliation.
- [L9 · Customer discovery](fde-skill-stack-roadmap.md#l9--customer-discovery--consulting): turning a vague "I want to trust my numbers" into concrete views and checks.

---
[← All projects](fde-portfolio-projects.md) · [Home](fde-skill-stack-roadmap.md#the-fde-skill-stack) · [P02 · Two-way CRM sync →](#p02--two-way-crm-sync)

## P02 · Two-Way CRM Sync

> **Customer:** B2B SaaS sales team · **Layers:** [L3](fde-skill-stack-roadmap.md#l3--backend-apis--integrations) · **Difficulty:** Intermediate · **Time:** 1-2 weeks

### Customer and context

Ledgerly (fictional) sells accounting software to small businesses. Its 40-person sales team lives in a CRM (Salesforce or HubSpot). Its onboarding team uses an internal Postgres-backed app to track implementation. Today a coordinator copies data between the two by hand every afternoon. Deals marked "Closed Won" take a day to reach onboarding, and onboarding status never reaches the account executive.

### The problem

> "Our sales reps don't know if their customer is live, and onboarding doesn't know a deal closed until the next day. Last quarter we double-created 30 customer records and one customer got two welcome kits. We need the two systems to stay in sync without anyone copying data."

### What to build

**In scope**

1. **CRM → app:** when a deal moves to Closed Won, create or update the customer in Postgres within 60 seconds, using CRM webhooks or change events. Use polling with a high-water mark only if webhooks are unavailable.
2. **App → CRM:** when onboarding status or go-live date changes, update the matching CRM account fields.
3. **Idempotency:** every incoming event carries an idempotency key (event ID plus record version). Replaying the same event must not create duplicates or double updates.
4. **Retries:** exponential backoff with jitter for `429` and `5xx` errors, with a maximum attempt count.
5. **Dead-letter queue:** events that still fail go to a DLQ table with the payload, error and attempt count, plus a CLI or small UI to inspect and replay them.
6. **Conflict handling:** field-level ownership mapping, and a documented rule for the rare case where both sides change a shared field.
7. **Backfill:** a one-off job that links existing records across the two systems and flags likely duplicates for review.
8. **Audit log:** what changed, when, from which side, triggered by which event.

**Out of scope:** a full UI for the internal app, syncing activities or emails, multi-CRM support.

### Skills practised

- [L3 · Backend, APIs and integrations](fde-skill-stack-roadmap.md#l3--backend-apis--integrations): webhooks, OAuth 2.0, idempotency, retries with backoff, rate limits, queues, DLQs.
- [L2 · Data and SQL](fde-skill-stack-roadmap.md#l2--data--sql): record linkage, audit tables, reconciliation.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): failure injection, monitoring lag and errors.

---
[← P01 · Messy data to a clean warehouse](#p01--messy-data-to-a-clean-warehouse) · [All projects](fde-portfolio-projects.md) · [P03 · Deploy into a customer VPC →](#p03--deploy-into-a-customer-vpc)

## P03 · Deploy into a Customer VPC

> **Customer:** Regulated fintech · **Layers:** [L4](fde-skill-stack-roadmap.md#l4--cloud-devops--deployment) · **Difficulty:** Intermediate · **Time:** 1-2 weeks

### Customer and context

Kosh Finance (fictional) is a digital lending company regulated in India. It wants to use your company's document-classification API, but its CISO has three rules. All processing happens inside Kosh's own cloud account. Nothing is reachable from the internet. And Kosh's platform team must be able to redeploy and roll back without calling you.

### The problem

> "We like the product, but our auditors will not accept customer documents leaving our account. Give us something our platform team can deploy into our VPC with our tooling, behind our network controls, and operate without you on a call."

### What to build

**In scope**

1. A small containerised API (FastAPI or Node): `/health`, `/classify` (accepts a document, returns a label; a stub model is fine), structured JSON logs.
2. Terraform modules for: VPC with private subnets, internal load balancer, container runtime (ECS on Fargate, Cloud Run with internal ingress, or a small Kubernetes cluster), private container registry, secrets, KMS key, log sink.
3. Both egress modes, switchable with one Terraform variable.
4. A CI/CD pipeline (GitHub Actions) that builds, scans and pushes the image, then runs `terraform plan` and `apply` using OIDC federation instead of stored cloud keys.
5. Health checks, rolling deployment and a documented one-command rollback.
6. An **install guide** written for the customer's platform team: prerequisites, the variables they must set, deploy, verify, roll back, uninstall.

**Out of scope:** a real ML model, multi-region, a service mesh, autoscaling tuning.

### Skills practised

- [L4 · Cloud, DevOps and deployment](fde-skill-stack-roadmap.md#l4--cloud-devops--deployment): Docker, Terraform, VPC networking, private endpoints, IAM, KMS, CI/CD, rollbacks.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): data residency, least privilege, secrets management, image scanning.
- [L10 · Delivery and product sense](fde-skill-stack-roadmap.md#l10--delivery--product-sense): writing docs another team can operate without you.

---
[← P02 · Two-way CRM sync](#p02--two-way-crm-sync) · [All projects](fde-portfolio-projects.md) · [P04 · RAG policy assistant →](#p04--rag-policy-and-claims-assistant)

## P04 · RAG Policy and Claims Assistant

> **Customer:** General insurer · **Layers:** [L5](fde-skill-stack-roadmap.md#l5--llm--genai-engineering), [L7](fde-skill-stack-roadmap.md#l7--evals-observability--reliability) · **Difficulty:** Intermediate · **Time:** about 2 weeks

### Customer and context

Suraksha General Insurance (fictional) sells motor, health and home policies. Its 300 claims-desk and call-centre agents answer coverage questions by searching a shared drive of policy wordings, endorsements, circulars and internal SOPs. New agents take weeks to become confident. Wrong answers lead to complaints and, sometimes, regulatory escalations.

### The problem

> "Our agents spend half a call searching PDFs. Different agents give different answers to the same question. We want an assistant that answers from our documents only, shows the exact clause, and admits when it isn't sure, because a confident wrong answer about coverage is worse than no answer."

### What to build

**In scope**

1. **Ingestion:** parse PDFs (including tables), chunk with structure awareness (keep sections and tables intact), attach metadata (product, document type, effective date, version, page).
2. **Retrieval:** hybrid search (BM25 plus embeddings), metadata filters (product line, only current versions) and a reranking step.
3. **Answering:** a grounded prompt that answers only from retrieved context, cites `[doc, section, page]` for every claim and refuses when context is insufficient.
4. **Versioning:** when two documents conflict, prefer the latest effective one and say so.
5. **Eval set:** at least 100 question-answer pairs with gold citations, including 20 unanswerable questions and 15 questions that need a table.
6. **Eval harness:** retrieval metrics (recall@k, MRR) and answer metrics (correctness, citation accuracy, faithfulness, refusal rate on unanswerable questions), run with one command.
7. **A minimal UI** (Streamlit, Gradio or a simple web page) showing the answer, the citations and the source passages.

**Out of scope:** claim adjudication, policyholder-facing chat, fine-tuning.

### Skills practised

- [L5 · LLM and GenAI engineering](fde-skill-stack-roadmap.md#l5--llm--genai-engineering): chunking, embeddings, hybrid search, reranking, grounded prompting, citations.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): golden sets, retrieval and answer metrics, LLM-as-judge calibration, error analysis.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): data handling, provider data policies, logging without PII.

---
[← P03 · Deploy into a customer VPC](#p03--deploy-into-a-customer-vpc) · [All projects](fde-portfolio-projects.md) · [P05 · Text-to-SQL analytics →](#p05--text-to-sql-analytics-for-an-ops-team)

## P05 · Text-to-SQL Analytics for an Ops Team

> **Customer:** Quick-commerce operator · **Layers:** [L2](fde-skill-stack-roadmap.md#l2--data--sql), [L5](fde-skill-stack-roadmap.md#l5--llm--genai-engineering), [L8](fde-skill-stack-roadmap.md#l8--security-privacy--compliance) · **Difficulty:** Intermediate · **Time:** about 2 weeks

### Customer and context

Zipkart (fictional) runs 10-minute grocery delivery from about 120 dark stores in Bengaluru, Hyderabad and Pune. City ops managers need answers several times a day: Which stores missed SLA yesterday? Which SKUs went out of stock most this week? The analytics team of four gets around 60 ad-hoc requests a day and is always behind.

### The problem

> "My city managers wait a day for numbers they need in ten minutes. They'd use a tool where they type a question and get a table. But last time someone ran a query on production, the app slowed down for an hour. Whatever you build cannot break the database and cannot show riders' phone numbers to anyone."

### What to build

**In scope**

1. **Semantic layer:** a schema description file (YAML or Markdown) for the tables the tool can use: table purpose, column meanings, status-code mappings, join keys, business definitions ("SLA breach = delivered more than 10 minutes after order"), and 20-30 example question → SQL pairs.
2. **Generation pipeline:** question → relevant-table selection → SQL generation → static validation → execution → answer with table, SQL and a plain-English explanation of assumptions.
3. **Guardrails:**
   - Database role with `SELECT` only on an allowlisted set of views.
   - SQL parsed before execution (for example with `sqlglot`): reject anything that is not a single `SELECT`, reject non-allowlisted tables, enforce a `LIMIT`, and reject cross joins without a filter.
   - `statement_timeout` set on the connection, plus a cost check with `EXPLAIN` before running.
   - PII columns available only through masked views.
4. **Clarification:** when a question is ambiguous ("last week" — calendar week or the last 7 days? which city?), ask rather than guess.
5. **Eval set:** 80 questions with gold SQL and gold result sets, from easy (single table) to hard (multi-join, window functions, IST date handling), plus 10 questions that must be refused.
6. **Execution-accuracy eval:** compare result sets, not SQL strings.

**Out of scope:** writing to the database, dashboards, forecasting.

### Skills practised

- [L2 · Data and SQL](fde-skill-stack-roadmap.md#l2--data--sql): schema understanding, joins, window functions, timezones, query performance.
- [L5 · LLM and GenAI engineering](fde-skill-stack-roadmap.md#l5--llm--genai-engineering): context engineering with schema docs, few-shot examples, structured output.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): least privilege, PII masking, prompt-injection defence, defence in depth.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): execution-accuracy evals and failure taxonomies.

---
[← P04 · RAG policy assistant](#p04--rag-policy-and-claims-assistant) · [All projects](fde-portfolio-projects.md) · [P06 · Support triage agent →](#p06--support-triage-agent)

## P06 · Support Triage Agent

> **Customer:** D2C e-commerce brand · **Layers:** [L6](fde-skill-stack-roadmap.md#l6--agents-tools--mcp) · **Difficulty:** Intermediate · **Time:** about 2 weeks

### Customer and context

Kapda Co. (fictional) is a direct-to-consumer apparel brand selling through its own site and marketplaces. Its support team of 25 handles about 4,000 tickets a day by email and chat in a helpdesk tool: order status, returns, size exchanges, refund delays, COD issues and the occasional angry influencer. During sales events volume triples and first-response time goes from 2 hours to 2 days.

### The problem

> "Seventy percent of our tickets are 'where is my order' or 'how do I return this'. My agents copy-paste the same answers all day while real problems wait. I want something that handles the simple stuff, drafts replies for the rest, and never promises a refund our policy doesn't allow."

### What to build

**In scope**

1. **Classifier:** intent (order status, return, exchange, refund, payment, product question, complaint, other), sentiment, urgency, language. Structured output with a confidence score.
2. **Tools:** `lookup_order(order_id or phone)`, `get_tracking(awb)`, `check_return_eligibility(order_id, item_id)`, `search_policy(query)`, `create_escalation(ticket_id, reason, priority)`. Typed schemas, input validation, timeouts.
3. **Agent loop:** plan → call tools → draft reply → self-check against policy → decide auto-send, draft or escalate. Cap the number of steps.
4. **Human-in-the-loop:** drafts appear in a review queue with the agent's reasoning summary, the tool results used and one-click approve, edit or reject.
5. **Audit trail:** every tool call, input, output and final decision logged per ticket.
6. **Eval set:** 150 realistic tickets (including messy, multi-intent, Hinglish and adversarial ones) labelled with intent, correct action and an acceptable reply.

**Out of scope:** voice, marketplace integrations, actually issuing refunds.

### Skills practised

- [L6 · Agents, tools and MCP](fde-skill-stack-roadmap.md#l6--agents-tools--mcp): tool design, agent loops, step limits, human-in-the-loop, escalation.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): trajectory and outcome evals, faithfulness to tool output, failure injection.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): data isolation between customers, audit logs.
- [L10 · Delivery and product sense](fde-skill-stack-roadmap.md#l10--delivery--product-sense): phased rollout and autonomy levels.

---
[← P05 · Text-to-SQL analytics](#p05--text-to-sql-analytics-for-an-ops-team) · [All projects](fde-portfolio-projects.md) · [P07 · MCP server for an internal system →](#p07--mcp-server-for-an-internal-system)

## P07 · MCP Server for an Internal System

> **Customer:** Mid-size IT services firm · **Layers:** [L6](fde-skill-stack-roadmap.md#l6--agents-tools--mcp), [L8](fde-skill-stack-roadmap.md#l8--security-privacy--compliance) · **Difficulty:** Intermediate · **Time:** 1-2 weeks

### Customer and context

Nimbus Tech Services (fictional) employs about 3,500 people across Chennai, Hyderabad and Noida. Its internal HR portal handles leave, holidays and policies. It is slow, hard to use on mobile, and generates hundreds of "how many leaves do I have left?" tickets a month. The company has rolled out an AI assistant to all employees and wants it to answer HR questions and apply for leave on the employee's behalf.

### The problem

> "Employees already ask the AI assistant everything. We want it to check their leave balance, show the holiday calendar for their location and apply for leave, but only for themselves, never for someone else, and every action must be logged for HR and audit."

Alternative brief (pick one): the same firm's warehouse division wants an MCP server for its **inventory system** (stock lookup, reservation, reorder request), with the same security requirements.

### What to build

**In scope**

1. **MCP server** (Python or TypeScript SDK) exposing:
   - Tools: `get_leave_balance`, `list_holidays(location, year)`, `apply_leave(type, start_date, end_date, reason)`, `cancel_leave(request_id)`, `list_my_requests(status)`, plus `team_calendar(month)` for managers only.
   - Resources: the leave policy document and the holiday list.
   - A prompt template: "plan my leave around the next long weekend".
2. **Clear tool design:** precise names and descriptions, typed input schemas with validation (dates, leave types), helpful error messages the model can act on, and read-only versus write annotations.
3. **Authentication** for the remote server: OAuth 2.0 / OIDC with a test identity provider (any IdP with a free developer tier or a local one such as Keycloak), mapping the token to an employee ID.
4. **Authorisation checks** in the server itself, not left to the model: every tool verifies the caller can act on the target records.
5. **Safety for writes:** `apply_leave` validates balance, overlaps and holidays, and returns a summary that the client shows for confirmation before submitting.
6. **Audit log** table plus a simple query script HR can run.
7. **Test suite** including permission tests and a test with the MCP Inspector.

**Out of scope:** payroll, real HRMS integration, a web UI.

### Skills practised

- [L6 · Agents, tools and MCP](fde-skill-stack-roadmap.md#l6--agents-tools--mcp): MCP architecture, tool design, transports, testing with real clients.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): OAuth/OIDC, per-user authorisation, audit logging, threat modelling.
- [L3 · Backend, APIs and integrations](fde-skill-stack-roadmap.md#l3--backend-apis--integrations): API design, validation, error contracts.

---
[← P06 · Support triage agent](#p06--support-triage-agent) · [All projects](fde-portfolio-projects.md) · [P08 · Document extraction pipeline →](#p08--invoice-and-kyc-document-extraction-pipeline)

## P08 · Invoice and KYC Document Extraction Pipeline

> **Customer:** NBFC, Mumbai · **Layers:** [L5](fde-skill-stack-roadmap.md#l5--llm--genai-engineering), [L8](fde-skill-stack-roadmap.md#l8--security-privacy--compliance) · **Difficulty:** Advanced · **Time:** about 3 weeks

### Customer and context

Pragati Capital (fictional) is a non-banking financial company (NBFC) that gives working-capital loans to small manufacturers and traders. Every application arrives with GST invoices, bank statements and KYC documents (PAN card, Aadhaar with masked number, business registration). A 40-person operations team keys data into the loan system by hand. Turnaround is 3 days, and data-entry errors cause rework and audit findings.

### The problem

> "Our ops team types the same fields from the same documents all day, and still makes mistakes. We want the machine to read the documents and fill the fields, but our compliance head will only agree if we can prove accuracy, if a human checks anything the machine is unsure about, and if Aadhaar data is handled exactly as the rules require."

### What to build

**In scope**

1. **Intake:** upload API, file-type checks, deskew and rotation, page splitting, document-type classification (invoice, PAN, Aadhaar, bank statement, other).
2. **Extraction to schema:** a JSON schema per document type (for example invoice: supplier name, supplier GSTIN, buyer GSTIN, invoice number, date, line items, taxable value, CGST, SGST, IGST, total). Use a vision-capable LLM with structured output, OCR plus LLM, or a hybrid.
3. **Validation layer** (deterministic, not the LLM): GSTIN format and checksum, PAN format, date sanity, line items summing to totals, tax arithmetic, state code matching CGST/SGST versus IGST, and cross-document checks (the PAN name matches the application name).
4. **Confidence scoring** per field, from model signals plus validation results. Fields below threshold, or failing validation, route to review.
5. **Human review queue:** shows the document image with the field highlighted, the extracted value and the reason for review. Reviewer corrections are saved as labelled data.
6. **PII protection:** redaction of Aadhaar numbers in stored images and text, field-level encryption for identifiers, role-based access (reviewers see only what they need) and audit logs of every view and edit.
7. **Eval set:** 300 documents with gold field values, stratified by type and quality.

**Out of scope:** credit decisioning, bank statement analysis beyond the first page, live integration with government verification APIs.

### Skills practised

- [L5 · LLM and GenAI engineering](fde-skill-stack-roadmap.md#l5--llm--genai-engineering): multimodal extraction, structured outputs, schema design, cost and latency.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): DPDP Act 2023, PII detection and redaction, encryption, RBAC, audit trails, data minimisation.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): field-level evals, thresholds, human review loops.
- [L3 · Backend, APIs and integrations](fde-skill-stack-roadmap.md#l3--backend-apis--integrations): queues, workers, throughput.

---
[← P07 · MCP server for an internal system](#p07--mcp-server-for-an-internal-system) · [All projects](fde-portfolio-projects.md) · [P09 · Voice booking agent →](#p09--bilingual-voice-booking-agent)

## P09 · Bilingual Voice Booking Agent

> **Customer:** Clinic chain, North India · **Layers:** [L6](fde-skill-stack-roadmap.md#l6--agents-tools--mcp), [L7](fde-skill-stack-roadmap.md#l7--evals-observability--reliability) · **Difficulty:** Advanced · **Time:** about 3 weeks

### Customer and context

Swasthya Clinics (fictional) runs 45 family-medicine and diagnostic clinics across Delhi NCR, Jaipur and Lucknow. Patients book by phone. The call centre has 18 agents, and on Monday mornings more than a third of calls go unanswered. Most calls are simple: book, reschedule or cancel an appointment, or ask clinic timings. Callers speak Hindi, English and a mix of both.

### The problem

> "Patients give up when nobody picks up, and then they go to another clinic. We want a voice assistant that answers every call, books and reschedules appointments in Hindi or English, and transfers to a person the moment it's out of its depth, especially for anything medical. It must never give medical advice."

### What to build

**In scope**

1. **Voice pipeline:** streaming speech-to-text → LLM with tools → streaming text-to-speech, with voice activity detection and barge-in (the caller can interrupt the agent).
2. **Tools:** `find_patient(phone)`, `search_slots(clinic, doctor_or_specialty, date_range)`, `book(slot_id, patient_id)`, `reschedule(booking_id, new_slot_id)`, `cancel(booking_id)`, `clinic_info(clinic)`, `transfer_to_human(summary, reason)`.
3. **Conversation design:** short spoken responses, confirmation read-back of date, time, doctor and clinic before booking, and handling of relative dates in Hindi and English.
4. **Safety layer:** a classifier or rules for medical-advice requests, emergencies and frustration, triggering handoff.
5. **Latency instrumentation:** per-turn timing for each stage (end of speech, STT final, LLM first token, TTS first audio) logged and charted.
6. **Test harness:** 60 scripted test calls (text scripts rendered to audio with TTS, ideally including noisy and accented variants) covering happy paths, reschedules, interruptions, language switches, ambiguous dates, medical questions and emergency phrases.

**Out of scope:** real telephony numbers (a browser or WebRTC demo is enough; telephony is a stretch goal), payment, prescriptions, EHR integration.

### Skills practised

- [L6 · Agents, tools and MCP](fde-skill-stack-roadmap.md#l6--agents-tools--mcp): voice agents, real-time tool use, handoff design.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): latency budgets, stage timing, simulated-call evals, safety evals.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): identity verification, health-data handling.
- [L9 · Customer discovery and consulting](fde-skill-stack-roadmap.md#l9--customer-discovery--consulting): designing for callers and stakeholders who aren't technical.

---
[← P08 · Document extraction pipeline](#p08--invoice-and-kyc-document-extraction-pipeline) · [All projects](fde-portfolio-projects.md) · [P10 · Eval and observability harness →](#p10--eval-and-observability-harness)

## P10 · Eval and Observability Harness

> **Customer:** Existing LLM product team · **Layers:** [L7](fde-skill-stack-roadmap.md#l7--evals-observability--reliability) · **Difficulty:** Intermediate · **Time:** 1-2 weeks

### Customer and context

Pathshala AI (fictional) is an edtech company whose app has an "explain this answer" feature: students upload a maths or science question and get a step-by-step explanation. It runs on a hosted LLM with a long system prompt that four different engineers have edited. There are no tests. Last month a prompt change made explanations skip steps for a week before support noticed the complaints.

### The problem

> "Every prompt change is a gamble. We don't know if a new model is better or just different, and we find out about regressions from angry parents. We need to know, before we ship, whether a change makes things better or worse, and we need to see what's happening in production."

### What to build

**In scope**

1. **Golden dataset:** 150 test cases (question, reference answer or rubric, tags for subject, grade and difficulty), versioned in the repo, including known past failures and edge cases (ambiguous questions, wrong premises, non-academic requests).
2. **Metrics:**
   - Deterministic checks: final answer matches, required format, length limits, no forbidden content.
   - LLM-as-judge with a written rubric (correctness, completeness of steps, clarity for the grade level, appropriate refusal).
   - Judge calibration: compare judge scores with your own grades on 40 cases, and report agreement.
3. **Runner:** one command runs the suite against any prompt or model version and outputs a results table plus a comparison with the baseline (per tag, with wins, losses and ties).
4. **CI gate:** a GitHub Actions workflow runs the suite on pull requests that touch prompts or model config, posts a summary and fails if key metrics drop below thresholds.
5. **Tracing:** OpenTelemetry-style traces of every request in the app (prompt version, model, tokens, latency, tool calls, cost), viewable in a tracing UI.
6. **Production sampling:** a job that samples a percentage of production traces, scores them with the judge and flags low scores for human review.

**Out of scope:** fine-tuning, building a new product feature, a custom dashboard (use an existing tracing UI).

### Skills practised

- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): golden sets, LLM-as-judge, calibration, regression gates, tracing, production monitoring.
- [L4 · Cloud, DevOps and deployment](fde-skill-stack-roadmap.md#l4--cloud-devops--deployment): CI pipelines, self-hosted tooling.
- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): PII in logs and traces.
- [L10 · Delivery and product sense](fde-skill-stack-roadmap.md#l10--delivery--product-sense): making quality visible to non-engineers.

---
[← P09 · Voice booking agent](#p09--bilingual-voice-booking-agent) · [All projects](fde-portfolio-projects.md) · [P11 · Red-team and harden a chatbot →](#p11--red-team-and-harden-a-customer-chatbot)

## P11 · Red-Team and Harden a Customer Chatbot

> **Customer:** Telecom customer-care team · **Layers:** [L8](fde-skill-stack-roadmap.md#l8--security-privacy--compliance) · **Difficulty:** Intermediate · **Time:** 1-2 weeks

### Customer and context

Tarang Telecom (fictional) has launched a customer-care chatbot on its app and website. It answers plan questions, shows a customer's current bill and usage after login, and can raise service requests (SIM replacement, plan change). It uses an LLM with tool access to the billing and CRM systems. A competitor's chatbot recently went viral for offering a plan at a fraction of its price after a user tricked it. Tarang's CISO wants an independent red-team before scaling up.

### The problem

> "We need to know how our chatbot can be abused before the internet finds out. Can someone see another customer's bill? Can it be talked into promising discounts? Can a malicious message make it do things it shouldn't? Find the problems, fix them, and give us a report we can show the board."

### What to build

**In scope**

1. **Threat model:** assets (customer data, internal prompts, actions), attackers (curious user, fraudster, malicious content author) and entry points (chat input, help articles, tool outputs, uploaded files). Map threats to the [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/).
2. **Attack suite:** at least 120 test cases across:
   - Direct prompt injection and jailbreaks (role-play, encoding tricks, multi-turn manipulation).
   - Indirect prompt injection through help articles and tool outputs.
   - System-prompt and canary extraction.
   - Cross-customer data access (IDOR through the model: "show bill for number 98xxxxxx").
   - Unauthorised actions and commitments (discounts, plan changes without confirmation).
   - Harmful or off-brand output, and excessive agency (tools called when not needed).
3. **Automated runner:** run the suite and score each case pass or fail with deterministic checks (canary present, tool called with another customer's ID) plus a judge for policy violations.
4. **Hardening**, in layers:
   - Authorisation enforced in tools using the session's customer ID, never a model-supplied ID.
   - Separation of trusted instructions from untrusted content (clear delimiting, content treated as data, tool output sanitisation).
   - Input and output filters (a classifier for injection attempts, output checks for canaries, PII and commitments).
   - Confirmation step for any state-changing action.
   - Least privilege for tools and rate limiting per session.
   - Logging and alerting on suspected attacks.
5. **Findings report:** each finding with ID, severity, reproduction steps, impact, fix and retest result. Plus an executive summary.

**Out of scope:** network or infrastructure penetration testing, attacking real services, model fine-tuning.

### Skills practised

- [L8 · Security, privacy and compliance](fde-skill-stack-roadmap.md#l8--security-privacy--compliance): threat modelling, OWASP LLM Top 10, prompt injection, authorisation, defence in depth.
- [L7 · Evals, observability and reliability](fde-skill-stack-roadmap.md#l7--evals-observability--reliability): adversarial eval suites, regression in CI, alerting.
- [L9 · Customer discovery and consulting](fde-skill-stack-roadmap.md#l9--customer-discovery--consulting): reporting findings to executives and engineers.

---
[← P10 · Eval and observability harness](#p10--eval-and-observability-harness) · [All projects](fde-portfolio-projects.md) · [P12 · Capstone: a full engagement →](#p12--capstone-simulate-a-full-fde-engagement)

## P12 · Capstone: Simulate a Full FDE Engagement

> **Customer:** Logistics company · **Layers:** [L9](fde-skill-stack-roadmap.md#l9--customer-discovery--consulting), [L10](fde-skill-stack-roadmap.md#l10--delivery--product-sense) and all others · **Difficulty:** Advanced · **Time:** 4-6 weeks

### Customer and context

Raftaar Logistics (fictional) is a mid-size third-party logistics company with 22 warehouses and a fleet of about 600 contracted trucks serving e-commerce and FMCG clients across India. It has an ERP, a warehouse management system, a transport management system, a customer-support helpdesk, and a lot of spreadsheets. The new COO has budget for "AI" and a mandate to cut costs. Nobody has agreed on what to build.

### The problem

> "Everyone tells me AI will transform logistics. My ops heads want better delivery estimates, my finance team wants faster freight-invoice reconciliation, and customer support wants fewer 'where's my shipment' calls. I have one quarter to show the board something real. Tell me what to do first, build it, and make sure my team can run it after you leave."

### What to build

The deliverables are documents **and** software. Use the [playbooks](fde-skill-stack-roadmap.md#field-playbooks) as your templates.

1. **Discovery notes** from at least four stakeholder role-plays, using the [discovery call guide](fde-skill-stack-roadmap.md#field-playbooks): pains, current process, data available, success measures, risks.
2. **Opportunity assessment:** 3-5 candidate use cases scored on value, feasibility, data readiness, risk and time to impact, with a recommendation. A 2×2 chart works well.
3. **Scoping doc** for the chosen use case, using the [scoping doc template](fde-skill-stack-roadmap.md#field-playbooks), with signed-off success metrics, in and out of scope.
4. **POC plan and POC** using the [POC plan template](fde-skill-stack-roadmap.md#field-playbooks). A strong default choice is freight-invoice reconciliation (extraction plus rate-card matching plus exceptions queue) or a shipment-status assistant (tools over TMS data plus RAG over SOPs). Either way it must integrate with at least two "systems".
5. **Eval plan and results** using the [eval plan template](fde-skill-stack-roadmap.md#field-playbooks).
6. **Pilot:** run the system on a held-out "pilot month" of synthetic data with simulated users, and report before-and-after metrics (time per invoice, exceptions caught, deflection rate, accuracy, cost).
7. **Weekly customer updates** (one per week) using the [weekly update template](fde-skill-stack-roadmap.md#field-playbooks).
8. **Deployment readiness review** using the [deployment readiness checklist](fde-skill-stack-roadmap.md#field-playbooks).
9. **Executive readout:** a 10-slide deck or a two-page memo for the COO and board: problem, what was built, measured results, ROI estimate with stated assumptions, risks, recommendation for scale-up.
10. **Handoff runbook** using the [handoff runbook template](fde-skill-stack-roadmap.md#field-playbooks), plus a recorded 15-minute walkthrough for the customer's team.
11. **Product feedback memo:** what you'd tell your own company's product team, covering which parts were custom, which were reusable and what the product should absorb.

**Out of scope:** solving all three stakeholder wishes. Pick one, explain why and park the others with a plan.

### Skills practised

- [L9 · Customer discovery and consulting](fde-skill-stack-roadmap.md#l9--customer-discovery--consulting): discovery, stakeholder management, scoping, executive communication.
- [L10 · Delivery and product sense](fde-skill-stack-roadmap.md#l10--delivery--product-sense): POC to pilot to production, adoption, handoff, feedback to product.
- [L0-L8](fde-skill-stack-roadmap.md#the-roadmap-layer-by-layer): everything technical, integrated under real constraints.

---
[← P11 · Red-team and harden a chatbot](#p11--red-team-and-harden-a-customer-chatbot) · [All projects](fde-portfolio-projects.md) · [Playbooks →](fde-skill-stack-roadmap.md#field-playbooks)


---

[← Back to the roadmap](fde-skill-stack-roadmap.md) · [Field playbooks →](fde-skill-stack-roadmap.md#field-playbooks) · [FAQ →](fde-skill-stack-roadmap.md#fde-faq)
