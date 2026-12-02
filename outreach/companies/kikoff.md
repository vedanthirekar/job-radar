# Kikoff
- Site: kikoff.com · San Francisco, CA · size ~250 (254 as of June 2026, Revelio Labs: https://www.reveliolabs.com/companies/kikoff/employees) · 33 tech H-1B filings
- What they do: Kikoff builds a consumer app that helps people build credit, with credit-builder accounts, an AI credit coach (Fynn) and debt tools.
- Hook: On June 30, 2026, Malo Le Magueresse (leads Data Engineering) wrote a Build blog post on Kikoff's third attempt at an internal AI assistant, Ask-Kikoff: it classifies each question by domain, runs a domain-specific agent with only the relevant tools (250+ capabilities via an in-house MCP), and uses a queue with parallel workers and re-queuing of stuck jobs. Quote: "The breakthrough was realizing the bot shouldn't try to know everything."
- Hook source: https://about.kikoff.com/build/askkikoff-ai-assistant
- Vedant's angle: His multi-agent ticket resolution project (LangGraph, FastAPI, PostgreSQL job queue, human approval for sensitive actions, 60-case golden set) mirrors Ask-Kikoff's routed agents and queue-based design.

## People
- Cynthia Chen, Founder & CEO · LinkedIn: not found · source: https://ffnews.com/news/kikoff-acquires-the-service-bureau-to-scale-enterprise-credit-infrastructure (quoted as CEO, July 2026) (email: pending Apollo)
- Malo Le Magueresse, Data Engineering lead (author of the hook post) · LinkedIn: not found · source: https://about.kikoff.com/build/askkikoff-ai-assistant (email: pending Apollo)
- Note: Christophe Chong is listed as Co-Founder & CTO on theorg.com (unverified profile, https://theorg.com/org/kikoff/org-chart/christophe-chong) but could not be confirmed as current, so the email goes to the CEO.

## Email draft
To: Cynthia Chen
Subject: AI Engineer reaching out about Kikoff's Ask-Kikoff assistant

Hi Cynthia,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Kikoff's internal AI tools like Ask-Kikoff. In June, Malo Le Magueresse wrote a post about Ask-Kikoff, an internal assistant that sorts each question by domain and hands it to a specialist agent with only the tools it needs, running on a queue of parallel workers.

I built something similar as a side project: a multi-agent system for resolving support tickets, with LangGraph, FastAPI and a PostgreSQL job queue, plus human approval for sensitive actions.

Would you be open to a 15-minute chat?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Cynthia Chen (244 chars): Hi Cynthia, I read Malo's June post on Ask-Kikoff routing questions to domain agents over a job queue. I'm an AI Engineer at Project 990 and built a multi-agent ticket system on a Postgres queue. Open to a 15-minute chat about Kikoff's AI work?
- Malo Le Magueresse (247 chars): Hi Malo, your June post on Ask-Kikoff was great, especially "specialize, then synthesize." I'm an AI Engineer at Project 990 and built a multi-agent ticket system with a Postgres job queue. Would you be open to referring me for AI roles at Kikoff?

## Log
- 2026-12-01 researched
