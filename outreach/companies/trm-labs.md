# TRM Labs
- Site: trmlabs.com · San Francisco, CA (offices in London, Singapore, Washington DC) · size ~500 (Fortune, 2026-09-09) · 8 tech H-1B filings
- What they do: Blockchain intelligence software (TRM Forensics, Transaction Monitoring, wallet screening) that crypto businesses, banks, and law enforcement use to trace funds and catch financial crime, now adding AI agents.
- Hook: Oct 22, 2026 TRM tech blog post by Danielle Gardner, "How we Built TRM MCP to Enable our Customers' Compliance Agents": built on the MCP TypeScript SDK; every write goes through MCP elicitation and the server refuses to write if the client can't show a review prompt; tool output is wrapped in tags against prompt injection; CI runs 20+ scenario evals with a real model and full workflow journeys graded by judge models. TRM MCP went GA in July 2026, letting agents in Claude or Cursor work transaction monitoring alerts, with each disposition requiring a logged written justification.
- Hook source: https://www.trmlabs.com/trm-tech-blog/how-we-built-trm-mcp-to-enable-our-customers-compliance-agents (also https://www.trmlabs.com/blockchain-intelligence-platform/product-and-bi-releases-july-2026)
- Vedant's angle: LLM-as-judge evaluation layer on the Project 990 pipeline (175,000+ nonprofits) plus the LangGraph ticket system with human approval for sensitive actions: matches TRM's judge-graded evals and write-approval design.

## People
- Rahul Raina, CTO and Co-Founder · LinkedIn: not found · source: https://trmlabs.com/about/rahul-raina (email: not looked up)
- Danielle Gardner, author of the TRM MCP tech blog post (title not found) · LinkedIn: not found · source: https://www.trmlabs.com/trm-tech-blog/how-we-built-trm-mcp-to-enable-our-customers-compliance-agents (email: not looked up)
- Notes: Esteban Castaño is Co-Founder and CEO. Size is right at the ~500 limit (Fortune, Sept 2026, $2B valuation). Danielle Gardner's role was not confirmed; she wrote the post on the tech blog, so likely engineering.

## Email draft
To: Rahul Raina
Subject: AI Engineer reaching out about TRM's MCP work

Hi Rahul,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on TRM MCP. In October, Danielle Gardner's post on the TRM tech blog explained how the team built it: every write goes through an approval prompt, and CI runs full workflows graded by judge models.

At Project 990 I use an LLM-as-judge layer to check the mission statements my pipeline writes for 175,000+ nonprofits, and my LangGraph ticket system holds sensitive actions for human approval.

Would you be open to a 15-minute chat, or could you point me to whoever hires for this team?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Rahul Raina (285 chars): Hi Rahul, the October post on how TRM built its MCP server stood out, especially elicitation for every write and judge-graded workflow evals in CI. I run an LLM-as-judge layer on a 175,000-nonprofit pipeline and built agents with human approval. Would love 15 minutes on TRM's AI work.
- Danielle Gardner (292 chars): Hi Danielle, your October post on building TRM MCP was one of the clearest I've read, especially refusing writes when a client can't show a review prompt. I build LLM agents with human approval and judge-based evals. If I'd fit TRM, would you refer me or point me to the right hiring manager?

## Log
- 2026-11-30 researched
