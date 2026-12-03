# NextRoll (AdRoll)
- Site: nextroll.com (product brand: adroll.com) · San Francisco, CA · size ~350 (Built In) · 11 tech H-1B filings
- What they do: AdRoll, an advertising platform for mid-sized and B2B marketers that runs campaigns across web, social, video, CTV and now AI tools, with an ABM product for account-based marketing.
- Hook: Launched the AdRoll MCP Server in open beta (May 27, 2026; press release, blog post by Skyler Ryan). It lets AI clients (Claude, ChatGPT, Cursor, n8n, Microsoft Copilot Studio) query campaign performance and ABM intent data, and create campaign drafts. Writes are draft-first: a marketer must review and publish each draft before it goes live; access follows the user's AdRoll permissions. Vibhor Kapoor (CEO): "AI is rapidly becoming an operating layer for marketing teams." Follow-up: Aug 13, 2026 ChatGPT ads pilot for select customers (Hans Fischmann, VP Product, quoted). Note: MCP launch is right at the ~6 month edge.
- Hook source: https://www.globenewswire.com/news-release/2026/05/27/3302012/0/en/adroll-launches-mcp-server-to-make-campaign-insights-and-actions-available-inside-ai-tools.html (also https://www.adroll.com/blog/adroll-mcp-server and https://www.adroll.com/about/news/adroll-expands-multichannel-advertising-through-chatgpt-ads-pilot)
- Vedant's angle: his multi-agent ticket resolution system (LangGraph, FastAPI, PostgreSQL job queue) holds sensitive actions for human approval, the same draft-first pattern as AdRoll's MCP writes.

## People
- Jay Webster, Chief Technology Officer (since May 2026; leads engineering, data science and operations; ex-CTO NaviStone) · LinkedIn: not found · source: https://www.adroll.com/about/news/nextroll-names-jay-webster-chief-technology-officer-as-adroll-builds-for-the-next-era-of-marketing-discovery (email: not looked up)
- Vibhor Kapoor, CEO · LinkedIn: not found · source: https://www.adroll.com/about/news/nextroll-names-vibhor-kapoor-chief-executive-officer and the MCP press release above (email: not looked up)
- Notes: No engineer or engineering manager found in public sources; Greenhouse board (job-boards.greenhouse.io/nextroll) showed only sales roles. Skyler Ryan wrote the MCP blog post (role not confirmed). Aislinn Ryan (Global Head of Supply Platforms and Strategy) wrote about MCP work with PubMatic (https://www.adroll.com/blog/why-ecosystem-collaboration-matters-agentic-advertising). Size from https://builtin.com/company/nextroll.

## Email draft
To: Jay Webster
Subject: AI Engineer reaching out about AdRoll's MCP server

Hi Jay,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on AdRoll's MCP and AI tools. In late May AdRoll opened a beta MCP server that lets Claude, ChatGPT and Cursor read campaign results and create campaign drafts, and each draft waits for a marketer to review it before it goes live.

I built a project with the same shape: a multi-agent ticket resolution system (LangGraph, FastAPI, a PostgreSQL job queue) where sensitive actions wait for human approval, tested against a 60-case golden set. At my job I run LLM pipelines over IRS filings for 175,000+ nonprofits.

Would you be open to a 15-minute chat?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Jay Webster (274 chars): Hi Jay, AdRoll's MCP server caught my eye, especially that every AI-created campaign stays a draft until a marketer approves it. I built a LangGraph agent system with the same human approval step. I'm an AI Engineer at Project 990. Open to 15 minutes about AdRoll's AI work?
- Vibhor Kapoor (278 chars): Hi Vibhor, your line that AI is becoming an operating layer for marketing teams stuck with me. I'm an AI Engineer at Project 990 and build LLM agents with human approval steps, like AdRoll's draft-first MCP server. Would you point me to the right person on the engineering side?

## Log
- 2026-12-02 researched
