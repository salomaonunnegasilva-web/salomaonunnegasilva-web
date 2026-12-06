# Gabriel da Silva Salomão

**Automation and applied-AI engineer** · Belo Horizonte, Brazil (UTC-3) · remote, in English

I build AI workflows that a business can trust: the model proposes, and business rules, permissions and people decide what happens. Day job: Business Process Automation Consultant at Redwood Software (enterprise workload automation, platform migrations, applied AI). Founder, Boost Solutions.

## What I work on

- **Applied AI with controls:** Claude agents with tool use and structured output, deterministic guardrails, human approval steps
- **RAG and MCP:** hybrid retrieval (BM25/full-text + embeddings), citations, read-only MCP servers, eval suites in CI
- **Enterprise automation:** job scheduling and orchestration, migrations between scheduling platforms, source-to-target verification
- **Integrations:** REST APIs, OAuth, mailbox flows, ERP-style data, spreadsheet and CSV pipelines

## Featured projects

All projects below are my own builds on synthetic or public data. None of them uses client material.

| Project | What it shows | Status |
|---|---|---|
| [shopify-support-agent](https://github.com/salomaonunnegasilva-web/shopify-support-agent) | Claude reads support emails, looks up orders through tools scoped to the sender, drafts a reply; code guardrails route it and a person approves before anything is sent. 37 tests. [Clickable demo](https://claude.ai/artifact/6rb3PaCnBBCYnQGmKnXqA7) | Demo, synthetic store |
| [erp-copilot-mcp](https://github.com/salomaonunnegasilva-web/erp-copilot-mcp) | Read-only MCP server over an ERP-style Postgres database and SOP PDFs: SQL guard, audit log, hybrid retrieval with page citations, OAuth 2.1 transport, 46-case eval suite in GitHub Actions | Demo, synthetic data |
| [eleicao-ia-2026](https://github.com/salomaonunnegasilva-web/eleicao-ia-2026) | RAG over official Brazilian public data (TSE, Câmara, Senado) with source adapters, a deterministic fallback and a clearly labelled synthetic forecast | Demo, public data |
| [job-opportunity-tracker](https://github.com/salomaonunnegasilva-web/job-opportunity-tracker) | Daily ranked digest of AI and data roles: Greenhouse collection, SQLite change history, source-health page, keyword baseline for a future model | Personal tool |

## Stack

Python · FastAPI · Claude API · Claude Code · MCP · PostgreSQL / pgvector · SQL · pandas · GitHub Actions · Redwood RunMyJobs

## Background

- B.Eng. Control and Automation Engineering, UFOP (2020)
- M.Sc. Artificial Intelligence, Woolf (with Udacity), in progress
- Portuguese (native) · English (fluent)

## Contact

[LinkedIn](https://www.linkedin.com/in/gabriel-d-949ab9161)
