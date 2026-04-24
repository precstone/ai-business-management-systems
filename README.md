# AI-Enhanced Business Management Systems

> Production platform embedding conversational AI into business management workflows for small and medium enterprises in Nigeria.

## Overview

A suite of business management platforms that replaces traditional tabular dashboards with **AI-driven conversational interfaces**. Business owners can query their operational data in natural language and receive automated analysis, summaries, and recommendations — not just numbers in tables.

## The problem

Most small and medium businesses run on spreadsheet-style dashboards that require the user to already know what question to ask. Owners without a technical or analytical background struggle to extract actionable insight from their own data, even when all the data is there. Reports are static; decisions are delayed.

## The solution

I integrated a large language model layer (Claude API) directly into the management system, enabling:

- **Natural language querying** — "What were my top 3 products last month?" returns an answer with context, not a raw table
- **Automated analysis** — the system proactively surfaces trends, anomalies, and opportunities without the user needing to build queries
- **AI-generated summaries** — daily, weekly, and monthly business summaries in plain language
- **Conversational decision support** — the user can have a back-and-forth with their business data

## Scale

- Deployed across multiple small and medium businesses in Nigeria
- Industries served: hospitality, retail, food service, and related sectors
- Multi-tenant architecture supporting concurrent client usage

## Tech stack

- **Backend:** PHP, MySQL
- **Frontend:** JavaScript, HTML, CSS
- **AI layer:** Claude API (Anthropic)
- **Deployment:** Shared and dedicated hosting environments

## Architecture (high level)
User (web browser)
|
v
PHP application  <->  MySQL (multi-tenant business data)
|
v
AI orchestration layer
|
v
Claude API (query interpretation + insight generation)
## Key technical decisions

- **Why an LLM over traditional BI?** Business owners were not using the dashboards. A conversational interface removed the learning curve and made the data actually usable.
- **Why Claude specifically?** Strong reasoning on tabular and narrative context, and reliable at translating business questions into structured data queries.
- **Multi-tenant schema design.** Row-level tenant isolation with indexed `tenant_id` columns across all business-data tables, minimizing cross-tenant query risk.
- **Cost control.** Common queries are cached and daily summaries are pre-generated to reduce per-request API cost.

## My role

Founder and sole developer of the platform. End-to-end ownership: requirements gathering, system design, development, deployment, client onboarding, and ongoing support.

## Status

🟢 **In active production.** Continuously extended based on client needs.

## Note on source code

The full source is not publicly available as it powers live client deployments with confidential business data. This repository documents the system's design and technical decisions.

---

**Built by [Precstone Iroroh](https://www.linkedin.com/in/iroroh-precstone/) — Founder, Unearth Tech Ltd**
