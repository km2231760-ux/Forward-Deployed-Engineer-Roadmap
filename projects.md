# FDE Portfolio Projects

Eight projects that mirror real Forward Deployed Engineer work. Each one is scoped like a client engagement: a problem, a client, constraints and a measure of success. Build at least four before you apply.

[Back to the roadmap](README.md)

## How to present every project

Hiring managers spend about two minutes on a project repo. Make each README answer these, in this order:

1. **The problem:** who has it and what it costs them today.
2. **The demo:** a video under 3 minutes, or a live link.
3. **How it works:** one architecture diagram.
4. **How well it works:** your eval numbers, latency and cost per request.
5. **What's next:** what you'd do with another two weeks.

---

## 1. Internal data API for an operations team

**Roadmap stage:** 1 · **Client:** a logistics company whose ops team pulls reports by hand from spreadsheets

- **Build:** load a public dataset into PostgreSQL, expose search and summary endpoints with FastAPI, add tests and a Dockerfile.
- **Constraints:** must run with one command; must not break when a column is missing.
- **Success measure:** all endpoints covered by tests in CI; response under 300 ms for the common queries.
- **Stretch:** add API keys and per-key rate limits.

## 2. Model selection report for invoice extraction

**Roadmap stage:** 2 · **Client:** a finance team that types invoice fields into their ERP by hand

- **Build:** extract vendor, date, GST number, line items and total from 50 sample invoices with three different models, validated against a JSON schema.
- **Constraints:** the CFO wants one recommendation with a cost estimate for 20,000 invoices a month.
- **Success measure:** field-level accuracy against your hand-labelled answer key, plus latency and monthly cost per model, in one table.
- **Stretch:** route easy invoices to the cheapest model and hard ones to the best, and show the blended cost.

## 3. Cited policy assistant with access control

**Roadmap stage:** 3 · **Client:** an HR team answering the same policy questions every day

- **Build:** a Q&A assistant over 40+ policy PDFs. Two roles (employee, manager) see different documents. Every answer cites its source passage.
- **Constraints:** an employee must never receive manager-only content; the assistant says "I don't know" when it can't find support.
- **Success measure:** score on a 30+ question test set, and a passing access-control test suite.
- **Stretch:** re-index automatically when a PDF changes, and show answer quality before and after one retrieval improvement.

## 4. Support-ticket triage agent with an MCP server

**Roadmap stage:** 4 · **Client:** a D2C brand whose support team is drowning in "where is my order" tickets

- **Build:** an agent that reads tickets from a mock helpdesk API, classifies them, looks up orders through an MCP server you write, drafts replies and waits for human approval before posting.
- **Constraints:** no irreversible action without approval; failed calls are retried without duplicates.
- **Success measure:** classification accuracy on 100 labelled tickets; share of drafts approved without edits.
- **Stretch:** add a Hindi or Kannada reply mode and evaluate it separately.

## 5. Eval and observability pack

**Roadmap stage:** 5 · **Client:** the team that owns project 3 or 4, after a bad answer reached a customer

- **Build:** an eval suite that runs in GitHub Actions, request tracing, PII masking before model calls, and a dashboard of latency, errors and cost.
- **Constraints:** a change that lowers the eval score must fail CI.
- **Success measure:** one measured improvement in cost or latency, with before and after numbers.
- **Stretch:** check your LLM judge against 50 human labels and report how often they agree.

## 6. Private deployment on a self-hosted model

**Roadmap stage:** 6 · **Client:** a bank that cannot send customer data to an outside API

- **Build:** deploy project 4 to a cloud account with Terraform, private networking and a secrets manager, then switch it to a self-hosted open model served with vLLM or Ollama.
- **Constraints:** no data leaves the private network; the whole environment can be recreated from code.
- **Success measure:** a data-flow diagram, a written runbook, and a quality comparison between the hosted and self-hosted model.
- **Stretch:** add autoscaling and measure cost per 1,000 requests at two load levels.

## 7. Multilingual voice agent for support calls

**Roadmap stage:** 4 to 6 · **Client:** an insurance company whose call centre handles routine policy questions

- **Build:** a voice agent that answers calls, handles two routine intents (policy status, payment due date) in English and one Indian language, and hands off to a human for anything else.
- **Constraints:** end-to-end response under 2 seconds; every call logged with a transcript.
- **Success measure:** intent accuracy on 50 recorded test calls, average latency, and handoff rate.
- **Stretch:** add a check that the agent never reads out a full policy number.

## 8. 48-hour prototype sprint and client proposal

**Roadmap stage:** 7 · **Client:** a real person with a real problem at work

- **Build:** interview them for 30 minutes, write a one-page proposal (scope, out of scope, timeline, cost, success metric), then build a working prototype in 48 hours.
- **Constraints:** the proposal fits on one page; the demo runs on their kind of data.
- **Success measure:** their feedback on the demo, in their words, in your README.
- **Stretch:** do it twice, for two different industries.

## Capstone: one full client engagement

**Roadmap stage:** month 12 · **Client:** a real small business, NGO or team at your workplace, or a detailed fictional client if you can't find one

Run one engagement from first meeting to handover, using the [templates](templates/). This is the project to lead with in interviews.

| Milestone | Deliverable | Done when |
| --- | --- | --- |
| 1. Discovery | Filled [discovery questionnaire](templates/discovery-questionnaire.md) | The problem, users, data and a baseline number are written down |
| 2. Proposal | [One-page proposal](templates/one-page-proposal.md) | The client agrees to the scope, out-of-scope list and success measure |
| 3. Walking skeleton | Thinnest end-to-end version on their kind of data | One real user completes the main task, however roughly |
| 4. Eval set | 30 to 50 test cases from their real examples | Scored automatically; baseline score recorded |
| 5. Hardening | Access control, PII masking, guardrails, error handling | Prompt-injection and permission tests pass |
| 6. Deployment | Running where the client can use it, from code | Monitoring and cost per month known; [runbook](templates/runbook.md) written |
| 7. Pilot | A week or two of real use | Success measure compared with the baseline |
| 8. Handover | [Handover checklist](templates/handover-checklist.md) complete | Someone else can run and change it; [product feedback note](templates/product-feedback-note.md) written |

**Show it as:** a case study README (problem, constraints, decisions, before and after numbers), a five-minute demo video and the filled templates with client details removed.

---

Want these projects reviewed by mentors who have shipped FDE work? Learnbay's [FDE course in Bangalore](https://www.learnbay.co/artificial-intelligence/forward-deployed-engineer-course-in-bangalore?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap) includes guided projects with mentor reviews.
