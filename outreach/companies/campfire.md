# Campfire
- Site: campfire.ai · San Francisco, CA (also New York and London) · size 150+ employees (unite.ai interview, Nov 3, 2026, https://unite.ai/john-glasgow-ceo-cfo-and-founder-of-campfire-interview-series) · 2 tech H-1B filings
- What they do: An AI-native ERP and general ledger for finance and accounting teams, with AI agents (Ember Agents, Migration Agent) that do accounting work.
- Hook: Migration Agent (launched Sep 3, 2026; blog post by Brendan Doyle, head of product): moves a company's general ledger into Campfire by mapping accounts and dimensions, validating and loading. "It is not autonomous, by design." "Every write requires human approval." It stops and asks on ambiguities like duplicate accounts or mapping conflicts, keeps a runbook per source system, and produces a reconciliation workbook (old vs new balance sheet, account by account, month by month, every figure a live formula traceable to the source export, balances verified two independent ways).
- Hook source: https://www.cpapracticeadvisor.com/2026/09/08/campfire-introduces-migration-agent/189823/ (quotes Doyle's Sep 3 blog post; press release: https://www.cfo.com/press-release/20260903-campfire-launches-migration-agent-to-automate-erp-data-migration-and-reconc/)
- Vedant's angle: Multi-agent ticket resolution system (LangGraph, FastAPI, PostgreSQL job queue) with human approval for sensitive actions and a 60-case golden test set: the same human-approves-every-write design.

## People
- John Glasgow, CEO, CFO and founder · LinkedIn: not found · source: https://unite.ai/john-glasgow-ceo-cfo-and-founder-of-campfire-interview-series (email: john@campfire.ai, Apollo 2026-12-06)
- Brendan Doyle, Head of Product (author of the Migration Agent post) · LinkedIn: not found · source: https://www.cpapracticeadvisor.com/2026/09/08/campfire-introduces-migration-agent/189823/ (email: pending Apollo)
- Notes: No CTO or engineering lead found. Campfire has an open AI Engineer posting (https://builtin.com/job/ai-engineer/7242750, seen in search results only, not opened). Brendan is product, not engineering, so his note asks for the right person rather than a referral.

## Email draft
To: John Glasgow <john@campfire.ai>
Subject: AI Engineer reaching out about Campfire's Migration Agent

Hi John,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Campfire's AI agents. In September Brendan Doyle wrote about Migration Agent, which moves a company's general ledger into Campfire: "It is not autonomous, by design." Every write needs human approval, and it stops and asks on a duplicate account or a mapping conflict.

I built a multi-agent ticket resolution system in LangGraph and FastAPI on the same idea: sensitive actions wait for a person to approve them, and a 60-case golden test set checks the agents before changes go out.

Would you be open to a 15-minute chat about engineering roles at Campfire?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- John Glasgow (271 chars): Hi John, Migration Agent being "not autonomous, by design", with human approval on every write, is a great call for a general ledger. I built a LangGraph agent system with human approval for sensitive actions, and I'm an AI Engineer at Project 990. Would love to connect.
- Brendan Doyle (275 chars): Hi Brendan, really liked your Migration Agent post, especially stopping to ask on mapping conflicts instead of guessing. I'm an AI Engineer at Project 990 and build agent systems with human approval steps. Open to connecting, and pointing me to the right engineering contact?

## Log
- 2026-11-28 researched
- 2026-12-06 email found in Apollo (john@campfire.ai); subject and opener rewritten to the new rule; Gmail draft created.
- 2026-12-07 email sent (confirmed in Gmail Sent)
- 2026-12-14 follow-up 1 sent to John Glasgow
- 2026-12-21 follow-up 2 sent to John Glasgow
