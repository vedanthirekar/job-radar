# You.com
- Site: you.com · San Francisco, CA (also New York) · size ~100 (Built In; ~50 in product and tech) · 8 tech H-1B filings
- What they do: Search and research APIs for AI agents and LLM apps (Web Search, Research, Answer, Finance Research APIs) plus an enterprise research product.
- Hook: "Web Search with Highlights" (Sep 1, 2026, by CPO Saurabh Sharma): a new extraction mode that returns verbatim, query-relevant passages. 95.17% on SimpleQA; costs about 11% more per question than Snippets but less per correct answer, and in a 1,329-question Braintrust eval it was about 35% cheaper per query than Claude Sonnet 5's built-in search at similar accuracy.
- Hook source: https://you.com/resources/highlights-parameter-web-search-api
- Vedant's angle: Methix: RAG assistant on Azure OpenAI where he cut costs about 20% by routing simple requests to a cheaper model; thinking in cost per good answer.

## People
- Saahil Jain, CTO (named Mar 17, 2026; one of the first hires in 2020, previously Head of AI) · LinkedIn: not found · source: https://you.com/resources/welcoming-saahil-jain-as-next-cto (email: saahil@you.com, Apollo 2026-11-29)
- Saurabh Sharma, Chief Product Officer (author of the Highlights post) · LinkedIn: not found · source: https://you.com/resources/highlights-parameter-web-search-api (email: pending Apollo)
- Notes: Co-founder Bryan McCann moved to an advisory role in March 2026. Richard Socher is CEO.

## Email draft
To: Saahil Jain
Subject: Cost per correct answer in the Highlights post

Hi Saahil,

The Highlights post made a point I keep thinking about: cost per question went up about 11% over Snippets, but cost per correct answer went down, and with Claude Sonnet 5 it came out about 35% cheaper than built-in search. That seems like the right way to measure search for agents.

At Methix I built a RAG assistant on Azure OpenAI and cut costs about 20% by routing simple requests to a cheaper model. Now, as an AI Engineer at Project 990, I run open-source models over IRS filings for 175,000+ nonprofits, where grounding the output is most of the work.

Would you be open to a 15-minute chat about engineering roles on the Search API team?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Saahil Jain (241 chars): Hi Saahil, the Highlights post framing search by cost per correct answer was sharp. I've built RAG and model routing at Methix and grounded LLM pipelines at Project 990, and would like to learn how You.com hires engineers for the Search API.
- Saurabh Sharma (235 chars): Hi Saurabh, your Highlights post was a clear read, especially the cost per correct answer numbers from the Braintrust eval. I'm an AI Engineer at Project 990 working on RAG and evals, and would like to learn who hires for the API team.

## Log
- 2026-11-29 researched
- 2026-11-29 email found in Apollo; Gmail draft created
