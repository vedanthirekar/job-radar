# Inngest
- Site: inngest.com · Remote-first, SF office · size ~27 on About page · 1 tech H-1B filings
- What they do: A durable execution platform for background jobs, queues and AI agent workflows, with retries, concurrency control and observability.
- Hook: "Sandboxes: isolated microVMs from any function" (Oct 6, 2026): step.sandbox.create starts a microVM in under a second, and every create, command and destroy call is a durable step on the run trace. Newer: webhook failure grouping (Nov 23, 2026, https://www.inngest.com/changelog/2026-11-23-webhook-recent-activity).
- Hook source: https://www.inngest.com/changelog/2026-10-06-sandboxes
- Vedant's angle: Multi-agent ticket resolution system: LangGraph, FastAPI, PostgreSQL job queue, human approval step.

## People
- Dan Farrelly, CTO & Founder · LinkedIn: not found · source: https://inngest.com/about (email: dan@inngest.com, Apollo 2026-12-03)
- Duc Nguyen, Engineering Manager · LinkedIn: not found · source: https://inngest.com/about (email: pending Apollo)
- Notes: CEO: Tony Holdstock-Brown.

## Email draft
To: Dan Farrelly
Subject: AI Engineer reaching out about Inngest's durable workflows

Hi Dan,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Inngest's durable execution platform. In October Inngest shipped Sandboxes, which start an isolated microVM from any function, and every create, command and destroy call becomes a durable step on the run trace. That's a clean way to make agent tool calls safe to retry.

In a side project I built a multi-agent ticket resolution system with LangGraph and FastAPI, using a PostgreSQL job queue for retries and a human approval step before sensitive actions. Getting the queue right was most of the work.

Would you be open to a 15-minute chat about engineering at Inngest?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Dan Farrelly (216 chars): Hi Dan, making every sandbox call a durable step is a great choice. I built a multi-agent ticket system on a Postgres job queue with human approval steps, and I'm an AI Engineer at Project 990. Would love to connect.
- Duc Nguyen (238 chars): Hi Duc, Inngest's Sandboxes launch, running each sandbox as a durable step, caught my eye. I built an agent system on a Postgres job queue and work as an AI Engineer at Project 990. If you think I'd fit, would you be open to referring me?

## Log
- 2026-11-26 researched
- 2026-12-01 enrichment: Apollo match found (CTO + Co-founder, Inngest) but the reveal stuck on Verifying at the daily limit; retry
- 2026-12-01 Duc Nguyen note rewritten (old one claimed Vedant follows the changelog, which he never said)
- 2026-12-03 email found in Apollo; subject and opener rewritten to the new rule; Gmail draft created
- 2026-12-04 email sent (confirmed in Gmail Sent)
- 2026-12-08 LinkedIn connection request with note sent to Dan Farrelly.
- 2026-12-08 LinkedIn request to Duc Nguyen not sent: no matching profile found on LinkedIn.
- 2026-12-09 follow-up 1 sent to Dan Farrelly
- 2026-12-16 follow-up 2 sent to Dan Farrelly
