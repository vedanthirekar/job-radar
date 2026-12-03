# Rocket Lawyer
- Site: rocketlawyer.com · San Francisco, CA · size ~319 (Built In) · 8 tech H-1B filings
- What they do: An online legal service for small businesses and families: legal document templates, AI legal help (Rocket Copilot), and on-demand access to attorneys through a membership.
- Hook: On Oct 14, 2026 Rocket Lawyer launched an MCP connector for Claude (post written by Alan Phillips, Software Engineering Senior Manager). From inside Claude, users can send a written legal question to a Rocket Lawyer attorney (answer typically within one business day), book a 20-minute live attorney consult (Claude checks availability for their state and topic), attach documents through a secure upload link, and check status; Claude checks plan entitlements. Claude itself does not give legal advice; attorneys handle every question. Related: Rocket Copilot, conversational legal help backed by attorneys, announced Sep 2, 2026.
- Hook source: https://www.rocketlawyer.com/newsroom/rocket-lawyer-brings-attorney-access-into-claude (also https://www.rocketlawyer.com/newsroom/rocket-copilot-conversational-legal-help-backed-by-attorneys)
- Vedant's angle: Methix AI assistant (Azure OpenAI, LangChain) that called tools, including an Azure SQL search over 200+ artist profiles, and routed simple requests to a cheaper model: the Claude connector is a set of tools an assistant calls on a user's behalf.

## People
- Sumit Malhotra, Chief Technology Officer (theorg lists "Chief Technology and AI Officer"; CTO since Nov 2021) · LinkedIn: not found · source: https://www.rocketlawyer.com/about-us/leadership and https://theorg.com/org/rocket-lawyer-incorporated/org-chart/sumit-malhotra (email: not looked up)
- Alan Phillips, Software Engineering Senior Manager (author of the Claude connector post) · LinkedIn: not found · source: https://www.rocketlawyer.com/newsroom/rocket-lawyer-brings-attorney-access-into-claude (email: not looked up)
- Notes: CEO is Paul Hollerbach (leadership page bio is inconsistent, says he resumed CFO role in 2021; newsroom has "Meet Paul Hollerbach, CEO" dated Sep 21, 2026). Size from https://builtin.com/company/rocket-lawyer (offices: SF, Denver, London, Ogden, Phoenix, Raleigh, São Paulo).

## Email draft
To: Sumit Malhotra
Subject: AI Engineer reaching out about Rocket Lawyer's Claude connector

Hi Sumit,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Rocket Lawyer's AI integrations. In October, Alan Phillips wrote about the new Rocket Lawyer connector for Claude, which lets people send a legal question to an attorney, book a 20-minute consult and upload documents without leaving the chat, while attorneys still give the advice.

At Methix I built an AI assistant with Azure OpenAI and LangChain that called tools, including a SQL search over 200+ artist profiles, and sent simple requests to a cheaper model to cut costs about 20%. I'd like to build tools like that for legal help.

Would you be open to a 15-minute chat?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Sumit Malhotra (272 chars): Hi Sumit, Alan Phillips' October post on Rocket Lawyer's Claude connector stood out: attorney questions and consult booking right inside a chat. I built a tool-calling AI assistant at Methix and now build LLM pipelines at Project 990. Open to 15 minutes about the AI team?
- Alan Phillips (262 chars): Hi Alan, your October post on the Rocket Lawyer MCP connector for Claude was clear and practical. I'm an AI Engineer at Project 990 and built a tool-calling assistant at Methix. If I'd fit on your team, would you point me to the right hiring manager or refer me?

## Log
- 2026-12-02 researched
