# Unit
- Site: unit.co · New York, NY · size 223 employees (Built In) · 1 tech H-1B filings
- What they do: Embedded finance platform that lets software companies offer bank accounts, cards, payments and lending to their own customers through Unit's APIs.
- Hook: "Why agents need financial infrastructure" by Kieran Pasco, VP New Products and Partnerships (Aug 12, 2026): the control layer decides "which actions require human approval" and what limits apply; builders choose which actions an agent may take alone and which go to a human first, and platform-enforced controls mean an agent "can't underprice it, skip a fee, or push it past the account's limits." Audit logs in the dashboard trace agent activity. Context: Unit passed $100B in annual transaction volume in June 2026 (Itai Damti, https://www.unit.co/blog/100-billion-in-annual-transaction-volume).
- Hook source: https://www.unit.co/guides/why-agents-need-financial-infrastructure
- Vedant's angle: multi-agent ticket resolution project (LangGraph, FastAPI, PostgreSQL job queue) with human approval for sensitive actions and a 60-case golden test set; same split between what the agent does alone and what goes to a person.

## People
- Doron Somech, Co-founder & CTO · LinkedIn: not found · source: https://fxnewsgroup.com/forex-news/platforms/leverate-founders-itai-damti-and-doron-somech-get-1-2b-valuation-for-new-fintech-unit/ (May 2022 article; current title not re-verified on unit.co) (email: doron@unit.co, Apollo 2026-12-07)
- Kieran Pasco, VP New Products and Partnerships (author of the hook guide; not an engineer) · LinkedIn: not found · source: https://www.unit.co/guides/why-agents-need-financial-infrastructure (email: pending Apollo)
- Notes: Itai Damti is Co-founder & CEO. No engineer found easily. Unit blog index https://www.unit.co/blog could not be fetched (blocked). Size from https://builtin.com/company/unit.

## Email draft
To: Doron Somech <doron@unit.co>
Subject: AI Engineer reaching out about Unit's agent payments work

Hi Doron,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Unit's infrastructure for AI agents. In August Kieran Pasco wrote a guide on why agents need financial infrastructure: the builder decides which actions an agent can take alone and which go to a human first, and Unit's platform controls keep an agent from skipping a fee or pushing past an account's limits.

I built a multi-agent ticket resolution system with LangGraph, FastAPI and a PostgreSQL job queue, where sensitive actions wait for human approval before they run.

Would you be open to a 15-minute chat about engineering roles at Unit, or could you point me to the right person?

## LinkedIn notes
- Doron Somech (243 chars): Hi Doron, Kieran's guide on agents and financial infrastructure drew a clear line between what an agent does alone and what needs a human. I built an agent system with that same approval step. AI Engineer at Project 990. Would love to connect.
- Kieran Pasco (229 chars): Hi Kieran, enjoyed your guide on why agents need financial infrastructure, especially platform controls that stop an agent skipping a fee. I'm an AI Engineer at Project 990 building agent systems. Would you be open to connecting?

## Log
- 2026-11-28 researched
- 2026-12-07 email found in Apollo (doron@unit.co); draft rewritten to the current rules; Gmail draft scheduled for 2026-12-08 13:23 ET.
- 2026-12-15 follow-up 1 sent to Doron Somech
- 2026-12-22 follow-up 2 sent to Doron Somech
