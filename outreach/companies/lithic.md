# Lithic
- Site: lithic.com · New York, NY · size 159 employees (Built In) · 2 tech H-1B filings
- What they do: Card issuing and processing APIs that let companies launch and control their own debit, credit and virtual card programs.
- Hook: "Meet Lithic Strata: Layered Controls for Agent Payments" by Robin Gandhi (Chief Product Officer) and Sumati Mehta (Product Marketing Lead), Nov 10, 2026: two models for agent payments (a staged wallet that turns stored cards into network agent tokens, and an issued agent card with a single-use token and mandate per purchase, falling back to a single-use virtual card if a merchant declines the token). Mandates record what the agent was told to do but don't stop bad transactions; the Authorization Intelligence rules engine does: "Transactions that fall outside policy are declined at authorization, so fewer of them reach the dispute process at all."
- Hook source: https://www.lithic.com/blog/lithic-strata-layered-controls-for-agent-payments
- Vedant's angle: multi-agent ticket resolution project where the agent proposes actions but sensitive ones wait for human approval; same split between recording intent and actually enforcing a limit.

## People
- Jason Kruse, Co-founder & CTO · LinkedIn: not found · source: https://www.lithic.com/about (email: jason@lithic.com, Apollo 2026-12-07)
- Robin Gandhi, Chief Product Officer (co-author of the hook post; not an engineer) · LinkedIn: not found · source: https://www.lithic.com/blog/lithic-strata-layered-controls-for-agent-payments (email: pending Apollo)
- Notes: Bo Jiang is Co-founder & CEO. Lithic also launched an MCP server (Apr 21, 2026) per https://lithic.com/product-updates. Size from https://builtin.com/company/lithic.

## Email draft
To: Jason Kruse <jason@lithic.com>
Subject: AI Engineer reaching out about Lithic's agent payments work

Hi Jason,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Lithic Strata. In November Robin Gandhi and Sumati Mehta wrote that a mandate records what an agent was told to do but doesn't stop a bad transaction. Lithic's Authorization Intelligence rules do, by declining out-of-policy spend at authorization before it becomes a dispute.

I built a multi-agent ticket resolution system with LangGraph and FastAPI, where the agent can propose actions but sensitive ones wait for human approval. Separating what the agent intends from what is actually allowed was the core design choice.

Would you be open to a 15-minute chat about engineering roles at Lithic, or could you point me to the right person?

## LinkedIn notes
- Jason Kruse (251 chars): Hi Jason, the Strata post's split between mandates and authorization rules is a clean way to keep agent payments in bounds. I'm an AI Engineer at Project 990 and built an agent system where sensitive actions need human approval. Would love to connect.
- Robin Gandhi (220 chars): Hi Robin, enjoyed the Strata post, especially the fallback to a single-use virtual card when a merchant declines the agent token. I'm an AI Engineer at Project 990 building agent systems. Would you be open to connecting?

## Log
- 2026-11-28 researched
- 2026-12-07 email found in Apollo (jason@lithic.com); draft rewritten to the current rules; Gmail draft scheduled for 2026-12-08 13:23 ET.
- 2026-12-15 follow-up 1 sent to Jason Kruse
- 2026-12-22 follow-up 2 sent to Jason Kruse
