# Forward Deployed Engineer Roadmap 2027 (India Edition)

A free, step-by-step roadmap to become a **Forward Deployed Engineer (FDE)**: the engineer who takes an AI product from a demo to a system running in production inside a client's own data, security rules and workflows.

Each stage lists what to learn, one project to build, and a checklist that tells you when to move on. The roadmap ends with India-specific job data (who hires, what listings ask for and what they pay) and an FAQ.

Maintained by [Learnbay](https://www.learnbay.co/?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap). Free to use, share and adapt under the [MIT License](LICENSE). If it helps you, star the repo so others can find it.

```mermaid
flowchart TD
    S0["Stage 0<br/>Check your starting point"] --> S1["Stage 1<br/>Production Python and software engineering"]
    S1 --> S2["Stage 2<br/>How LLMs work, choosing a model"]
    S2 --> S3["Stage 3<br/>RAG on messy client data"]
    S3 --> S4["Stage 4<br/>Agents, tools and integrations"]
    S4 --> S5["Stage 5<br/>Evals, observability, security, cost"]
    S5 --> S6["Stage 6<br/>Deploying inside the client's environment"]
    S4 -. "start alongside Stage 4" .-> S7["Stage 7<br/>Discovery, scoping, handover, product feedback"]
    S6 --> S8["Stage 8<br/>Portfolio, resume and interviews"]
    S7 --> S8
```

**In this repo:** the roadmap (this page) · [8 portfolio projects](projects.md) · [interview prep](interview-prep.md) · [templates FDEs use every week](templates/) · [glossary](glossary.md)

---

## Contents

- [What is a Forward Deployed Engineer?](#what-is-a-forward-deployed-engineer)
- [FDE vs Solutions Engineer vs AI Engineer](#fde-vs-solutions-engineer-vs-ai-engineer)
- [The FDE engagement lifecycle](#the-fde-engagement-lifecycle)
- [How to use this roadmap](#how-to-use-this-roadmap)
- [12-month plan at a glance](#12-month-plan-at-a-glance)
- [Fast track for experienced engineers](#fast-track-for-experienced-engineers)
- [Stage 0: Check your starting point](#stage-0-check-your-starting-point)
- [Stage 1: Production Python and software engineering](#stage-1-production-python-and-software-engineering)
- [Stage 2: How LLMs work, and choosing a model](#stage-2-how-llms-work-and-choosing-a-model)
- [Stage 3: RAG on messy client data](#stage-3-rag-on-messy-client-data)
- [Stage 4: Agents, tools and integrations](#stage-4-agents-tools-and-integrations)
- [Stage 5: Evals, observability, security and cost](#stage-5-evals-observability-security-and-cost)
- [Stage 6: Deploying inside the client's environment](#stage-6-deploying-inside-the-clients-environment)
- [Stage 7: Discovery, scoping and handover](#stage-7-discovery-scoping-and-handover)
- [Optional specialisation tracks](#optional-specialisation-tracks): voice AI, data, regulated deployments, SaaS
- [Stage 8: Portfolio, resume and interviews](#stage-8-portfolio-resume-and-interviews)
- [Readiness scorecard](#readiness-scorecard)
- [FDE jobs in India: who hires, what they ask, what they pay](#fde-jobs-in-india-who-hires-what-they-ask-what-they-pay)
- [FAQ](#faq)
- [Glossary](glossary.md) and [templates](templates/)
- [Learn with mentors in Bangalore or online](#learn-with-mentors-in-bangalore-or-online)
- [Contributing](#contributing)

---

## What is a Forward Deployed Engineer?

A Forward Deployed Engineer sits with the client and makes an AI system work in their real environment: their data, their security rules, their users. Palantir made the role famous, and companies rolling out AI now hire for it directly.

An FDE is judged on one thing: did the system go live inside the client's business and deliver the result that was promised? That makes the job half engineering and half client work. You write production code every day, and you also run discovery calls, scope the work, get it past security review and train the client's team to run it.

## FDE vs Solutions Engineer vs AI Engineer

| | Forward Deployed Engineer | Solutions Engineer | AI Engineer |
| --- | --- | --- | --- |
| Core job | Get AI running inside the client's stack | Prove the product fits what the buyer needs | Build AI models and product features |
| Works mostly with | Client engineers, inside the client's environment | The sales team and the buyer | Their own product team |
| Ships production code | Yes, daily | Mainly demos and prototypes | Yes |
| Owns go-live and handover | Yes | Rarely | Sometimes |
| Usual background | Developers, architects, support engineers | Pre-sales or consulting | ML or software engineering |

## The FDE engagement lifecycle

Every FDE engagement moves through the same five stages. The roadmap stages below map to them.

| Stage | What you do | Roadmap stages that prepare you |
| --- | --- | --- |
| **Scope** | Run discovery with business users and turn a messy problem into a costed AI solution | 2, 7 |
| **Build** | Retrieval, agents and integrations against the client's systems and data | 1, 3, 4 |
| **Deploy** | Get it past security review, into production, monitored and within budget | 5, 6 |
| **Hand over** | Train the client's team, write the runbooks and measure business impact | 5, 7 |
| **Feed back** | Turn what you learned on site into product requests your own company's product team can act on | 7 |

The last stage is the one most roadmaps skip. FDEs see how the product breaks in real client environments before anyone else does. Companies hire FDEs partly for that signal, so writing it up clearly is part of the job.

## How to use this roadmap

- **Time:** about 12 months at 8 to 10 hours a week. If you already ship backend code at work, skip most of Stage 1 and finish in 8 to 9 months. With 5+ years as a software engineer, use the [fast track](#fast-track-for-experienced-engineers): about 3 to 4 months.
- **Order:** do Stages 1 to 6 in order. Start Stage 7 alongside Stage 4, since client skills take the longest to build.
- **Projects over certificates:** every stage ends with one project. Put each in its own public repo with a README, a demo video and a short "what I would do next" section. Hiring managers read these. See [projects.md](projects.md) for full briefs.
- **Move on when the checklist is done,** not when the month is over.
- **Every resource linked here is free.** Each stage lists a few to start with. You don't need all of them.

## 12-month plan at a glance

| Month | Stage | Deliverable by the end of the month |
| --- | --- | --- |
| 1 | 1 | Internal data API with tests and a Dockerfile ([project 1](projects.md#1-internal-data-api-for-an-operations-team)) |
| 2 | 1 to 2 | CI on every push; first model calls with validated JSON output |
| 3 | 2 | Model selection report with quality, latency and cost ([project 2](projects.md#2-model-selection-report-for-invoice-extraction)) |
| 4 | 3 | Cited Q&A over real documents, with a 30-question test set |
| 5 | 3 to 4 | Access control tested ([project 3](projects.md#3-cited-policy-assistant-with-access-control)); first discovery conversation done |
| 6 | 4 | MCP server for one client system; second discovery conversation |
| 7 | 4 to 5 | Triage agent with human approval ([project 4](projects.md#4-support-ticket-triage-agent-with-an-mcp-server)); one-page proposal written |
| 8 | 5 | Evals failing CI on regressions, tracing, PII masking ([project 5](projects.md#5-eval-and-observability-pack)) |
| 9 | 5 to 6 | Cost or latency cut by a measured amount; Terraform environment up |
| 10 | 6 | Private deployment on a self-hosted model with a runbook ([project 6](projects.md#6-private-deployment-on-a-self-hosted-model)) |
| 11 | 7 + a track | 48-hour sprint ([project 8](projects.md#8-48-hour-prototype-sprint-and-client-proposal)); start one [specialisation track](#optional-specialisation-tracks) |
| 12 | 8 | [Capstone](projects.md#capstone-one-full-client-engagement) finished; [readiness scorecard](#readiness-scorecard) at 4+; applications out |

## Fast track for experienced engineers

*For software engineers with 5+ years of production experience. About 3 to 4 months at 8 to 10 hours a week.*

You already have most of what Stage 1 teaches, and much of Stage 6. Career guides agree on where experienced engineers fall short when they move into FDE roles: deploying AI systems, working directly with clients, and the interview rounds that aren't about code. The fast track spends your time there.

| Weeks | Focus | What to do |
| --- | --- | --- |
| 1 | [Stage 0](#stage-0-check-your-starting-point) | Take the self-check. From [Stage 1](#stage-1-production-python-and-software-engineering), do only the "coding with AI agents" item. |
| 2 to 4 | [Stages 2](#stage-2-how-llms-work-and-choosing-a-model) and [3](#stage-3-rag-on-messy-client-data) | Model choice backed by numbers, RAG with access control. Build [project 3](projects.md#3-cited-policy-assistant-with-access-control). |
| 5 to 8 | [Stages 4](#stage-4-agents-tools-and-integrations) and [5](#stage-5-evals-observability-security-and-cost) | Agents, MCP, evals in CI, PII handling. Build [project 4](projects.md#4-support-ticket-triage-agent-with-an-mcp-server) and [project 5](projects.md#5-eval-and-observability-pack). |
| 9 to 10 | [Stage 6](#stage-6-deploying-inside-the-clients-environment), AI parts only | Self-hosted open models (vLLM or Ollama), air-gapped deployment, getting an AI system through a security review. Skip the general cloud and Kubernetes basics you know. |
| 3 to 12, alongside | [Stage 7](#stage-7-discovery-scoping-and-handover) | Run discovery conversations, write a one-page proposal, do the 48-hour sprint ([project 8](projects.md#8-48-hour-prototype-sprint-and-client-proposal)). Use the [templates](templates/). |
| 11 to 14 | [Stage 8](#stage-8-portfolio-resume-and-interviews) | Practise the [decomposition round](interview-prep.md#decomposition-round) and [client role-play](interview-prep.md#client-role-play-round) first. Most experienced engineers lose offers there, not in coding. |

**Don't skip**

- **Evals (Stage 5).** Writing tests for code you control is familiar; measuring a system whose output varies is the habit backend engineers most often lack.
- **The client side (Stage 7).** Your engineering will be assumed. What gets tested is whether you can scope a vague problem, explain trade-offs to non-engineers and say no without losing the client.

**Use the experience you have**

- Turn past integrations, migrations, incidents and on-call work into client-style stories for interviews: the situation, the constraint, what you decided and the measured result.
- If you've worked with internal customers, other teams or vendors, that counts as client work. Say so on your resume.
- Four projects are enough for you: 3, 4, 5 and 8 above. Depth matters more than count.

---

## Stage 0: Check your starting point

*Week 0*

Tick what you can already do. Two or more unticked boxes in a group means start at that stage.

- [ ] Write a Python script that reads a CSV, calls a web API and writes results to a database (Stage 1)
- [ ] Explain what a token, a context window and temperature are (Stage 2)
- [ ] Explain why a chatbot over company documents gives wrong answers, and two ways to fix it (Stage 3)
- [ ] Describe the difference between a workflow and an agent (Stage 4)
- [ ] Say how you would know an AI feature got worse after a change (Stage 5)
- [ ] Deploy a container to a cloud provider (Stage 6)
- [ ] Run a 30-minute requirements call with a non-technical person (Stage 7)

## Stage 1: Production Python and software engineering

*Months 1 to 2*

Client systems are mostly APIs, databases and old code. An FDE who can't read and extend them can't deploy anything.

**Learn**

- Python for production: type hints, virtual environments, `async`/`await`, logging, error handling
- Building APIs with [FastAPI](https://fastapi.tiangolo.com/): routes, request validation, background tasks
- SQL: joins, indexes, transactions; PostgreSQL as your default database
- Git workflows: branches, pull requests, code review
- Testing with `pytest`: unit tests, fixtures, mocking external APIs
- [Docker](https://docs.docker.com/get-started/): images, containers, `docker compose` for a multi-service app
- Reading unfamiliar code: tracing a request through a codebase you didn't write
- **Coding with AI agents** such as [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview), [Cursor](https://docs.cursor.com/) or [GitHub Copilot](https://docs.github.com/en/copilot): use them to explore a client codebase and draft changes fast, then read, test and own every line they write. Many FDE coding interviews now allow them and watch how you check their output.

**Build:** an internal API for a fake company. Load a public dataset into PostgreSQL, expose search and summary endpoints with FastAPI, cover them with tests and ship it with a Dockerfile.

**You're ready when**

- [ ] Someone can clone your repo and run the whole app with one command
- [ ] Your tests run in GitHub Actions on every push
- [ ] You can add a new endpoint to someone else's FastAPI project in under an hour
- [ ] You can explain and defend every line an AI coding agent wrote for you

**Free resources**

- [The Python Tutorial](https://docs.python.org/3/tutorial/) (official)
- [FastAPI tutorial](https://fastapi.tiangolo.com/tutorial/)
- [SQLBolt](https://sqlbolt.com/): interactive SQL lessons, then the [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html)
- [Pro Git](https://git-scm.com/book/en/v2): the free Git book
- [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/) (MIT): shell, Git, debugging, tooling
- [pytest: get started](https://docs.pytest.org/en/stable/getting-started.html)

## Stage 2: How LLMs work, and choosing a model

*Months 2 to 3*

Clients ask "which model should we use?" in the first meeting. You need an answer backed by numbers on their task, not by benchmarks.

**Learn**

- Tokens, context windows, sampling (temperature, top-p) and why outputs vary
- Calling model APIs: [OpenAI](https://platform.openai.com/docs), [Anthropic](https://docs.anthropic.com/), [Google Gemini](https://ai.google.dev/gemini-api/docs) and open models via [Hugging Face](https://huggingface.co/docs)
- Structured outputs (JSON schemas) and function calling
- Prompt engineering: instructions, examples, output formats
- Context engineering: deciding what goes into the context window, in what order, and what stays out
- Model selection on three axes: quality on the client's task, latency, and cost per 1,000 requests
- Prompt injection: what it is and why it matters once a model reads client data

**Build:** a model comparison harness. Pick one realistic task (for example, extracting fields from 50 invoices). Run it on three models, score accuracy against a hand-labelled answer key, and report quality, average latency and cost per 1,000 documents in a table.

**You're ready when**

- [ ] You can explain to a manager, with your own numbers, why you'd pick one model over another
- [ ] Your outputs are validated against a schema, and failures are retried or flagged
- [ ] You can show one prompt injection against your own app and the fix

**When is fine-tuning worth it?**

Clients often ask to "train the model on our data". Usually what they need is better retrieval (Stage 3) or better prompts and examples. Fine-tuning earns its cost when:

- the output must follow a fixed format or tone that prompting can't hold reliably,
- a smaller, cheaper model has to match a larger one on one narrow, high-volume task, or
- the data can't leave the client, so you fine-tune an open model they host.

It is the wrong tool for teaching a model facts that change: those belong in retrieval. Before recommending it, show that prompting and retrieval fall short on your eval set.

Methods worth knowing by name: LoRA and QLoRA (train a small add-on instead of the whole model, so it fits on one GPU), distillation (train a small model on a large model's outputs), and preference tuning such as DPO (teach the model which of two answers is better). To learn the mechanics, see the [OpenAI fine-tuning guide](https://platform.openai.com/docs/guides/fine-tuning) and Hugging Face [PEFT](https://huggingface.co/docs/peft) for open models.

**Free resources**

- [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) (Andrej Karpathy, 1-hour talk)
- [Neural networks series](https://www.3blue1brown.com/topics/neural-networks) (3Blue1Brown): how transformers work, visually
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)
- [Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) (Anthropic) and [prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering) (OpenAI)

## Stage 3: RAG on messy client data

*Months 4 to 5*

Most first FDE projects are "let our staff ask questions of our documents". The demo takes a day. Making it accurate on the client's real data, with their access rules, is the job.

**Learn**

- Parsing real documents: PDFs with tables, scanned files, slide decks, wikis
- Chunking strategies and why chunk size changes answer quality
- Embeddings and vector databases (pgvector, Qdrant, Elasticsearch, or a managed option)
- Hybrid search (keyword plus vector) and reranking
- Metadata filters and **document-level access control**: a user must only retrieve what they're allowed to see
- Citations: every answer points to the passage it came from
- Keeping the index fresh when source documents change
- Frameworks: [LlamaIndex](https://docs.llamaindex.ai/) or LangChain, and when to write it yourself

**Build:** a cited Q&A assistant over a set of HR or policy documents. Two user roles see different documents. Every answer shows its sources, and the assistant says "I don't know" when retrieval finds nothing relevant.

**You're ready when**

- [ ] You have a test set of 30+ questions with expected answers, and you report a score on it
- [ ] A user from role A can never get an answer built from role B's documents (you have a test for this)
- [ ] You can explain one change you made that raised the score, and by how much

**Free resources**

- [What is retrieval-augmented generation?](https://www.pinecone.io/learn/retrieval-augmented-generation/) (Pinecone)
- [Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) (Anthropic): a measured way to cut retrieval failures
- [LlamaIndex: understanding RAG](https://docs.llamaindex.ai/en/stable/understanding/)
- [pgvector](https://github.com/pgvector/pgvector): vector search inside PostgreSQL
- [DeepLearning.AI short courses](https://www.deeplearning.ai/short-courses/): several free 1-hour RAG and agent courses

## Stage 4: Agents, tools and integrations

*Months 5 to 7*

Clients want AI that does things: updates a ticket, drafts a reply in the CRM, checks an order. That means connecting models to their systems safely.

**Learn**

- Tool calling, and when a fixed workflow beats an autonomous agent
- Agent frameworks: [LangGraph](https://langchain-ai.github.io/langgraph/), LlamaIndex agents, CrewAI or Google ADK; learn one well
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/): writing an MCP server that exposes a client system as tools
- Integrating with real APIs: authentication (OAuth 2.0, API keys), pagination, rate limits, webhooks
- Making actions safe: idempotency, retries, timeouts, dry-run mode
- Human-in-the-loop: approval steps before anything irreversible
- Memory and state across a multi-step task

**Build:** a support-ticket triage agent. It reads new tickets from a mock helpdesk API, classifies them, looks up the customer's order through an MCP server you write, drafts a reply and waits for a human to approve before posting.

**You're ready when**

- [ ] The agent never takes an irreversible action without approval
- [ ] A failed API call is retried safely and never creates a duplicate
- [ ] You can draw the agent's control flow on a whiteboard and explain each step

**Free resources**

- [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic): when to use workflows, when to use agents
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)
- [MCP: build a server](https://modelcontextprotocol.io/quickstart/server) (official quickstart)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) (official docs)
- [OAuth 2.0 Simplified](https://www.oauth.com/): how client systems will make you authenticate

## Stage 5: Evals, observability, security and cost

*Months 7 to 9*

This is what separates a demo from a deployment. Clients sign off when you can prove the system works, stays safe and fits the budget.

**Learn**

- Building evaluation sets from real or realistic examples, and scoring them
- Evaluating each kind of system on its own terms: RAG (did it retrieve the right passages, is the answer faithful to them), agents (did it finish the task, were the tool calls correct and safe), and voice (latency, interruptions handled, task completed)
- LLM-as-judge: when it helps, and how to check the judge against human labels
- Drift: noticing when real inputs stop looking like your test set, and refreshing the set from production samples
- Regression testing: run your evals in CI so a prompt or model change can't silently make things worse
- Tracing and monitoring with [OpenTelemetry](https://opentelemetry.io/docs/) or an LLM observability tool: latency, errors, token use per request
- Security: the [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/), prompt injection and jailbreak defences, poisoned documents in a RAG index, guardrails on input and output
- Handling personal data: masking PII before it reaches a model, logging rules, India's Digital Personal Data Protection Act, 2023
- Cost and latency, the levers in rough order of effort:
  1. Shorter prompts and prompt caching for repeated context
  2. Streaming, so users see the first words sooner
  3. Routing easy requests to smaller, cheaper models
  4. Batching offline work
  5. For self-hosted models: quantization (smaller weights, e.g. 4-bit GGUF), the KV cache and continuous batching in servers like vLLM, and speculative decoding
- Knowing where the time goes in one request: network, retrieval, time to first token, generation, tool calls

**Build:** take your Stage 3 or Stage 4 project and add an eval suite that runs in GitHub Actions, request tracing, PII masking and a one-page cost report (cost per request today, and after one optimisation).

**You're ready when**

- [ ] A pull request that lowers your eval score fails CI
- [ ] You can show the slowest request of the day and explain why it was slow
- [ ] You cut cost or latency by a measured amount and can show before and after

**Free resources**

- [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) (Hamel Husain)
- [Evaluating model performance](https://platform.openai.com/docs/guides/evals) (OpenAI)
- [promptfoo](https://www.promptfoo.dev/docs/intro/): open-source eval and red-teaming in CI
- [Langfuse docs](https://langfuse.com/docs): open-source LLM tracing and monitoring
- [Microsoft Presidio](https://microsoft.github.io/presidio/): open-source PII detection and masking
- [Ragas](https://docs.ragas.io/): open-source metrics for RAG and agent evaluation
- [Optimizing your LLM in production](https://huggingface.co/blog/optimize-llm) (Hugging Face): quantization, attention and KV cache explained
- [Data protection framework](https://www.meity.gov.in/data-protection-framework) (MeitY, Government of India): the DPDP Act and Rules

## Stage 6: Deploying inside the client's environment

*Months 9 to 10*

Client systems rarely look like a tutorial. Expect private networks, strict security reviews and sometimes no internet access at all.

**Learn**

- One cloud in depth (AWS, GCP or Azure): networking, IAM, managed databases, secrets
- Kubernetes basics: deployments, services, config, scaling
- Infrastructure as code with Terraform
- CI/CD pipelines that build, test, scan and deploy
- Running open models yourself with [vLLM](https://docs.vllm.ai/) or [Ollama](https://ollama.com/) for clients who can't send data outside, and sizing the GPU: model weights plus KV cache must fit in its memory
- An LLM gateway (for example [LiteLLM](https://docs.litellm.ai/)) in front of all model calls: one place for keys, fallbacks between providers, rate limits and cost tracking
- Safe rollouts: shadow deployment (the new version runs on real traffic but its answers aren't shown), canary releases and instant rollback
- Private and air-gapped deployments, data residency in India
- Passing a security review: architecture diagram, data-flow diagram, threat model
- Runbooks and on-call: what to do when it breaks at 2 AM

**Build:** deploy your Stage 4 agent to a cloud account with Terraform, behind private networking, with secrets in a secrets manager, a CI/CD pipeline and a written runbook. Add a second mode that runs fully on a self-hosted open model.

**You're ready when**

- [ ] You can tear down and recreate the whole environment from code
- [ ] You have a data-flow diagram a security team could review
- [ ] Someone else could follow your runbook to restart and roll back the service

**Free resources**

- [Kubernetes basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/) (official interactive tutorial)
- [Terraform tutorials](https://developer.hashicorp.com/terraform/tutorials) (HashiCorp)
- Free cloud training: [AWS Skill Builder](https://skillbuilder.aws/), [Google Cloud Skills Boost](https://www.cloudskillsboost.google/), [Microsoft Learn for Azure](https://learn.microsoft.com/en-us/training/azure/)
- [vLLM quickstart](https://docs.vllm.ai/en/latest/getting_started/quickstart.html): serving open models yourself
- [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) (Google, free book): monitoring, on-call and incident response
- Template in this repo: [runbook](templates/runbook.md)

## Stage 7: Discovery, scoping and handover

*Months 10 to 12, started alongside Stage 4*

The engineering gets you the interview. Client skills decide whether you get the offer and whether your projects survive after you leave.

**Learn**

- Running discovery: asking about the current process, the cost of the problem and how success will be measured
- Turning a vague request into a scoped, costed one-page proposal with milestones
- Defining success metrics the client's leadership cares about (hours saved, tickets deflected, errors avoided)
- Demoing to executives: lead with their problem, show it working on their data, keep it short
- Handling change requests and saying no without losing the client
- Handover: training users, writing documentation and measuring impact after go-live
- **Product feedback:** writing up what broke or was missing at the client as a short, evidence-backed note your product team can act on, and telling a one-off client request apart from a pattern across clients

**Build:** two artefacts from FDE practice.

1. **A 48-hour prototype sprint.** Take a brief on day one and show a working demo two days later. Record the demo.
2. **A scoped, costed proposal.** Interview a real person about a real problem at their work (a friend, a family business). Write a one-page proposal with scope, timeline, cost and success metric.

**You're ready when**

- [ ] You've run at least two discovery conversations with non-technical people
- [ ] Your proposal states what is out of scope as clearly as what is in
- [ ] Your demo video is under five minutes and starts with the problem, not the tech
- [ ] You've written one product feedback note from a project, using the [template](templates/product-feedback-note.md)

**Free resources**

- [How to Talk to Users](https://www.youtube.com/watch?v=MT4Ig2uqjTc) (Eric Migicovsky, Y Combinator): asking questions that get real answers in discovery
- [A day in the life of a Palantir Forward Deployed Software Engineer](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1) (Palantir blog)
- [Architecture decision records](https://adr.github.io/): recording what you decided and why, for the team that inherits it
- [Diátaxis](https://diataxis.fr/): a simple way to structure handover documentation
- Templates in this repo: [discovery questionnaire](templates/discovery-questionnaire.md), [one-page proposal](templates/one-page-proposal.md), [handover checklist](templates/handover-checklist.md), [product feedback note](templates/product-feedback-note.md)

## Optional specialisation tracks

*Month 11, or once Stages 1 to 7 are done. Pick one that matches the clients you want to work with.*

Most FDE job posts want the core skills above plus depth in one area. Each track adds a few topics and one project.

**Track A: Voice AI agents** (support centres, banks, insurers, healthcare)

- Cascaded pipelines (speech-to-text, LLM, text-to-speech) versus speech-to-speech models
- Turn-taking: knowing when the caller has finished (endpointing), letting them interrupt (barge-in), recovering from false interruptions
- A latency budget for every step, streaming speech output, and filler phrases while a slow tool call runs
- Telephony basics: phone calls over SIP, keypad input (DTMF), voicemail detection, transferring a call to a human with context
- Accents, background noise and switching languages mid-call, which matter a lot in India
- Testing with simulated callers; cost per minute
- Frameworks: [Pipecat](https://docs.pipecat.ai/) or [LiveKit Agents](https://docs.livekit.io/agents/)
- **Project:** [project 7](projects.md#7-multilingual-voice-agent-for-support-calls)

**Track B: Data and analytics** (GCCs, retail, BFSI analytics teams)

- Pipelines and orchestration with [Apache Airflow](https://airflow.apache.org/docs/), transformations with [dbt](https://docs.getdbt.com/)
- Large-scale processing with [Apache Spark](https://spark.apache.org/docs/latest/), lakehouse tables (Delta Lake or Iceberg)
- Text-to-SQL and analytics assistants: letting business users ask questions of a warehouse safely, with row-level security
- Data quality checks before anything reaches a model
- **Project:** an analytics assistant over a public dataset in a warehouse, answering 30 test questions with the SQL it ran shown beside every answer

**Track C: Regulated and secure deployments** (banks, insurers, government, defence)

- Air-gapped and on-premises installs: offline model weights, internal package mirrors, no outbound calls
- Audit trails: who asked what, what the system answered, from which sources
- Mapping controls to a framework such as the [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework), plus India's DPDP Act and sector regulators (RBI, IRDAI, SEBI)
- Model risk documentation: what the model is for, how it was tested, where it fails
- **Project:** extend [project 6](projects.md#6-private-deployment-on-a-self-hosted-model) with an audit log, an offline install script and a two-page model risk note

**Track D: SaaS product FDE** (AI startups, software companies)

- Configuring and extending your own company's product for each client rather than building from scratch
- TypeScript and React for client-facing tools and dashboards
- Multi-tenant design: keeping each client's data, prompts and settings apart
- Writing [product feedback notes](templates/product-feedback-note.md) that change the roadmap
- **Project:** a multi-tenant copilot where two demo clients share the code but never see each other's data, with a test that proves it

## Stage 8: Portfolio, resume and interviews

*Month 12*

- **Portfolio:** pin your best four project repos on your GitHub profile. Each README should answer: what problem, for whom, how it works, how well it works (your eval numbers), what you'd do next.
- **Resume:** one page. Lead every bullet with a result ("cut answer errors from 31% to 9% on a 50-question test set"), then the stack.
- **Interviews:** FDE loops usually include a coding round, an AI system design round, a decomposition (open-ended case) round and a client role-play. Practise all four with [interview-prep.md](interview-prep.md).
- **Search widely:** use the job titles listed below, not only "Forward Deployed Engineer".

**Free resources**

- [Tech Interview Handbook](https://www.techinterviewhandbook.org/): resumes, behavioural answers, negotiation
- [The System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Forward Deployed Engineer interview guide](https://www.aced.io/blog/forward-deployed-engineer-interview-the-definitive-2026-guide-fde) (Aced): round-by-round notes by company

## Readiness scorecard

Score yourself before you apply. Be strict: score what you can show, not what you've read about. Apply when your average is 4 or more and nothing is at 1.

| Area | 1: Not yet | 3: Getting there | 5: Ready |
| --- | --- | --- | --- |
| **Production code** | Scripts that run on your laptop | Tested API in Docker | Changed a codebase you didn't write, with tests, CI and an AI coding agent you can explain |
| **LLM applications** | Followed tutorials | Built RAG or an agent | Chose a model and design with your own numbers on quality, latency and cost |
| **Evals and quality** | Checked outputs by eye | Have a test set | Evals run in CI and a change that lowers the score fails the build |
| **Deployment and security** | Ran it locally | Deployed to a cloud | Private deployment from code, PII masked, data-flow diagram and runbook written |
| **Client skills** | No conversations yet | One discovery conversation | Several discovery conversations, a signed-off style proposal and a 48-hour sprint demo |
| **Communication** | Explain tech to engineers | Explain to a manager | Five-minute demo to a non-technical audience that starts with their problem |
| **Interview readiness** | Haven't practised | Practised coding | All four round types practised, timed, including decomposition and client role-play |

Print it, score it monthly from month 6, and put the lowest score first in next month's plan.

---

## FDE jobs in India: who hires, what they ask, what they pay

### Demand

Forward Deployed Engineer job postings in India grew nearly 19x between June 2025 and June 2026, with roles open across Bengaluru, Hyderabad, Chennai, Delhi and Mumbai ([Indeed data via Analytics India Magazine](https://analyticsindiamag.com/ai-news/forward-deployed-engineer-job-postings-in-india-grew-nearly-19x-in-a-year-report)).

### Who hires

| Employer group | Examples and evidence | Likely FDE work |
| --- | --- | --- |
| IT services majors | TCS, Infosys, LTIMindtree and Cognizant are building FDE teams ([Analytics India Magazine, Jul 2026](https://analyticsindiamag.com/it-services/inside-indian-its-scramble-to-build-an-army-of-forward-deployed-engineers)) | Deploying AI for enterprise clients |
| Global capability centres (GCCs) | Bengaluru has about 1,080 GCC units ([Zinnov, Jul 2026](https://zinnov.com/centers-of-excellence/5-reasons-why-bengaluru-is-top-choice-for-your-next-gcc-setup-blog/)) | Rolling shared AI platforms out to the parent company's business units |
| AI product startups | Sarvam AI is hiring FDEs for clients such as Tata Capital, SBI Life, CRED, IDFC and LIC ([Analytics India Magazine, Jul 2026](https://analyticsindiamag.com/ai-news/sarvam-ai-opens-hiring-for-forward-deployed-engineers)) | Configuring, integrating and evaluating the product inside an enterprise client |
| Cloud providers | Google Cloud lists FDE roles for GenAI and Applied AI | Building on Vertex AI and BigQuery with customers |
| SaaS companies | Handshake, Sprinto, Neuron7 and Gushwork have listed FDE roles | Onboarding enterprise customers and building on the product |

### Global companies known for FDE roles

The role started at Palantir and spread to AI labs and AI-heavy software companies. Interview guides and job posts exist for each company below. Titles vary, so search them all.

| Company | What the role is called | Note |
| --- | --- | --- |
| Palantir | Forward Deployed Software Engineer (FDSE); Deployment Strategist for the less code-heavy track | The company that made the role famous |
| OpenAI | Forward Deployed Engineer | Loop includes a customer-facing take-home |
| Anthropic | Forward Deployed Engineer, in its Applied AI team | Asks for years of technical, customer-facing experience |
| Databricks | Forward Deployed Engineer | Runs a dedicated decomposition round |
| Scale AI, ElevenLabs, Cognition | Forward Deployed Engineer | AI product companies with published FDE interview guides |
| Salesforce | Forward Deployed Engineer | Has written publicly about the role |

Sources: [Aced FDE interview guide](https://www.aced.io/blog/forward-deployed-engineer-interview-the-definitive-2026-guide-fde), [Salesforce on the FDE role](https://www.salesforce.com/blog/forward-deployed-engineer/), [The Pragmatic Engineer on FDEs](https://newsletter.pragmaticengineer.com/p/forward-deployed-engineers).

### What job listings ask for

From a sample of Bengaluru FDE listings (Sarvam AI, Handshake, Sprinto, Google Cloud, Neuron7, Gushwork and a Weekday AI client):

- **Experience:** from 1 to 2 years up to 6+ years; the middle of the range is 2 to 4 years
- **Languages:** Python in most listings; TypeScript and React, or Java, Go or C#, in some
- **Cloud:** any of AWS, GCP or Azure; Docker and Kubernetes as a plus
- **LLM stack:** RAG, tool use, context engineering and eval pipelines, with LangGraph, LlamaIndex, CrewAI or Google ADK, and MCP servers
- **Client work:** embedding with enterprise customers, discovery calls, onboarding and training, being the main technical contact
- **Work model:** mostly on site in Bengaluru, with some hybrid and remote roles

### What FDEs earn in India

Pay depends on who reports it. Self-reported data sits lower; staffing firms quote more for engineers with client deployments behind them.

| Source | What it measures | Figure |
| --- | --- | --- |
| Glassdoor (Jan 2026) | Average base pay, self-reported, 28 salaries | About ₹12 LPA, range ₹9 to 16 LPA |
| TeamLease Digital (2026) | Pay band for entry-level FDEs | ₹18 to 25 LPA |
| TeamLease Digital (2026) | Pay band for senior FDE roles | Up to ₹85 LPA or more |

Sources: Glassdoor figure via [Analytics India Magazine, Oct 2026](https://analyticsindiamag.com/ai-news/forward-deployed-engineer-job-postings-in-india-grew-nearly-19x-in-a-year-report); TeamLease Digital figures via [Analytics India Magazine, Jul 2026](https://analyticsindiamag.com/it-services/inside-indian-its-scramble-to-build-an-army-of-forward-deployed-engineers). These describe the market; your offer depends on experience, employer and skills.

### Job titles to search

Forward Deployed Engineer, Forward Deployed AI Engineer, Forward Deployed Software Engineer, Applied AI Engineer, AI Deployment Engineer, Customer Engineer (AI), Field AI Engineer, AI Solutions Engineer.

---

## FAQ

**Do I need a machine learning research background to become an FDE?**
No. FDE work is about integrating and deploying models, not training new ones. Strong software engineering, LLM application skills and client communication matter more. Fine-tuning is useful later but rarely the first thing a client needs.

**Can a fresher become a Forward Deployed Engineer?**
It's hard but possible. Most listings ask for 2 to 4 years of experience, and some ask for 1 to 2. Freshers improve their chances with deployed projects that have real users, measured results and a public demo.

**Which programming language should I learn for FDE roles?**
Python first. It appears in most FDE listings. Add TypeScript if you want SaaS product roles, or Java if you target enterprise and banking clients.

**How long does it take to become an FDE?**
About 12 months part-time from a developer background using this roadmap, or 8 to 9 months if you already ship backend code. With 5+ years as a software engineer, about 3 to 4 months on the [fast track](#fast-track-for-experienced-engineers). From a non-coding background, add 3 to 6 months for programming basics.

**Is an FDE the same as a solutions engineer?**
No. A solutions engineer mostly proves the product fits before the sale. An FDE ships production code inside the client's systems after the sale and owns go-live. See the [comparison table](#fde-vs-solutions-engineer-vs-ai-engineer).

**Are FDE jobs in Bangalore remote?**
Mostly not. The Bengaluru listings we reviewed are mostly on site, with a few hybrid or remote roles. Client-facing work usually needs you in the room.

**I'm a software engineer with 5+ years of experience. Is this roadmap still useful?**
Yes, for the parts you likely haven't done: deploying AI systems, client work, and the decomposition and client role-play interview rounds. Skip what you know with the [fast track](#fast-track-for-experienced-engineers).

**Do I need to pay for a course to follow this roadmap?**
No. Everything here is free to follow on your own. A structured course helps if you want live mentoring, deadlines, reviewed projects and placement support.

---

## Learn with mentors in Bangalore or online

This roadmap is free and complete on its own. If you'd rather learn it with live classes, mentors who review your projects, and placement support, Learnbay runs a 12-month [Forward Deployed Engineer course in Bangalore](https://www.learnbay.co/artificial-intelligence/forward-deployed-engineer-course-in-bangalore?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap) for working professionals. It covers the stages above with 400+ hours of live classes, optional project sessions at the BTM Layout lab, and IIT Patna, IBM and Microsoft certificates. Outside Bangalore, the same program runs [online across India](https://www.learnbay.co/artificial-intelligence/forward-deployed-engineer-course?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap).

Further reading from Learnbay:

- [FDE courses in India, ranked](https://www.learnbay.co/blogs/best-forward-deployed-engineer-courses-in-india?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap)
- [FDE courses in Bangalore, side by side](https://www.learnbay.co/blogs/best-forward-deployed-engineer-courses-in-bangalore?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap)
- [Generative AI skills employers hire for](https://www.learnbay.co/blogs/top-generative-ai-skills-to-get-hired?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap)
- [Agentic AI projects recruiters notice](https://www.learnbay.co/blogs/agentic-ai-projects-that-get-you-hired?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap)
- [Agentic AI: frameworks, use cases and ethics](https://www.learnbay.co/blogs/agentic-ai-ultimate-guide-to-frameworks-use-cases-and-ethics?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap)
- [AI jobs in India that pay well](https://www.learnbay.co/blogs/ai-jobs-in-india?utm_source=github&utm_medium=referral&utm_campaign=fde-roadmap)

---

## Contributing

Found a broken link, a better resource or an outdated figure? Open an issue or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 Learnbay. Use it, share it and adapt it; keep the copyright notice.

*Last updated: December 2026.*
