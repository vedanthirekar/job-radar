# Wealthfront
- Site: wealthfront.com · Palo Alto, CA · 201-500 (Built In lists ~390) · 11 tech H-1B filings
- What they do: Consumer app for automated investing and high-yield cash accounts.
- Hook: On Nov 2, 2026 engineer Calvin Li published "Learnings from building our public MCP server" on the Wealthfront engineering blog. The server lets users connect their cash and investing accounts to AI apps, which can read balances, holdings and tax lots. Lessons: Streamable HTTP with synchronous calls only; OAuth with user-generated client IDs (Dynamic Client Registration deferred); tools shaped around what users ask (e.g. "open tax lots") worked better for agents than tools shaped around data entities; field descriptions must be precise (one agent read "accountId" as the account number on statements).
- Hook source: https://eng.wealthfront.com/2026/11/02/learnings-from-building-our-public-mcp-server/ (Calvin Li, Nov 2, 2026); backups: https://eng.wealthfront.com/2026/10/05/unsupervised-topic-discovery-with-text-embeddings/ (Eli Berg, Oct 5, 2026)
- Vedant's angle: Methix assistant (Azure OpenAI, LangChain) with tools including an Azure SQL search over 200+ artist profiles: same problem of giving a model tools over real user data.

## People
- Julien Wetterwald, Chief Technology Officer · LinkedIn: not found · source: https://ir.wealthfront.com/corporate-governance/management-team (email: not found in Apollo, 2026-12-11)
- Calvin Li, Engineer (author of the MCP post; title not stated) · LinkedIn: not found · source: https://eng.wealthfront.com/2026/11/02/learnings-from-building-our-public-mcp-server/ (email: not found in Apollo, 2026-12-11)
- Notes: Kal Iyer is VP of Engineering (same IR page), a backup contact. CEO David Fortunato not targeted (company over 50 people).

## Email draft
To: Julien Wetterwald
Subject: AI Engineer reaching out about Wealthfront's MCP server work

Hi Julien,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Wealthfront's AI and MCP projects. In November Calvin Li wrote about building Wealthfront's public MCP server, which lets AI apps read a user's balances, holdings and tax lots. His point was that tools shaped around user questions, like "open tax lots," work better for agents than tools shaped around data.

At Methix I built an assistant with Azure OpenAI and LangChain whose tools included a SQL search over 200+ artist profiles: the same problem of giving a model tools over real user data.

Would you have 15 minutes to talk, or could you point me to the right person?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Julien Wetterwald (261 chars): Hi Julien, Calvin Li's post on Wealthfront's public MCP server makes a practical point about shaping tools around what users ask. I'm an AI Engineer at Project 990 and built a tool-using LLM assistant at Methix. Open to a quick chat about Wealthfront's AI work?
- Calvin Li (297 chars): Hi Calvin, your post on building Wealthfront's MCP server, including the "accountId" field description story, was a practical read. I'm an AI Engineer at Project 990 and built a tool-using LLM assistant at Methix. If I'd fit Wealthfront's team, would you refer me or point me to the right manager?

## Log
- 2026-12-03 researched
- 2026-12-11 enrichment: no Apollo match for Julien Wetterwald
- 2026-12-11 enrichment: no Apollo match for Calvin Li
