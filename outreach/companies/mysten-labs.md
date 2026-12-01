# Mysten Labs
- Site: mystenlabs.com · Palo Alto, CA · size ~217 (Revelio Labs, June 2026) · 8 tech H-1B filings
- What they do: Builds the Sui blockchain and the Walrus storage network, and since October 2026 runs an AI unit building agent trust and AI infrastructure on top of them.
- Hook: On Oct 6, 2026, Mysten and Google Cloud announced the Verifiable Agent Arbiter (VAA), an evidence layer for enterprise AI agents: prompts, model outputs, tool calls, and policy decisions stay in customer-controlled Google Cloud Storage, while cryptographic proofs go on Walrus and are coordinated on Sui, so counterparties can replay disputes and reconstruct incidents (e.g. prompt injection vs. log tampering). Evan Cheng quoted: "we need systems to ensure they cannot exceed their authority." On Oct 16, 2026, Kevin Boon became CEO and Cheng moved to CTO to personally lead a new AI business unit for agent trust products and native AI infrastructure. (Earlier: Walrus Memory, a portable encrypted memory layer for AI agents with MCP support and Python/TypeScript SDKs, launched June 3, 2026; Kostas Chalkias quoted.)
- Hook source: https://www.hpcwire.com/aiwire/2026/10/06/mysten-labs-announces-verifiable-agent-arbiter-in-collaboration-with-google-cloud/ (VAA); https://thedefiant.io/news/people/kevin-boon-succeeds-evan-cheng-as-mysten-labs-ceo and https://www.kucoin.com/news/flash/mysten-labs-establishes-ai-division-ceo-evan-cheng-becomes-cto (AI unit); https://www.streetinsider.com/PRNewswire/Walrus+Launches+Walrus+Memory+as+Portable+Memory+Layer+for+AI+Agents/26597825.html (Walrus Memory)
- Vedant's angle: Multi-agent ticket resolution project (LangGraph, FastAPI) with human approval for sensitive actions and LangSmith tracing of every tool call: the same "what was the agent allowed to do, and what did it do" record VAA makes verifiable.

## People
- Evan Cheng, Co-founder & CTO (leads the new AI unit; CEO until Oct 2026) · LinkedIn: not found · source: https://thedefiant.io/news/people/kevin-boon-succeeds-evan-cheng-as-mysten-labs-ceo (email: not looked up)
- Kostas Chalkias, Co-founder & Chief Cryptographer · LinkedIn: not found · source: https://www.streetinsider.com/PRNewswire/Walrus+Launches+Walrus+Memory+as+Portable+Memory+Layer+for+AI+Agents/26597825.html (email: not looked up)
- Notes: Sam Blackshear (co-founder, former CTO) left for Anthropic in Aug 2026 (https://cointelegraph.com/news/mysten-labs-tech-chief-joins-anthropic-to-work-on-ai-security), so do not contact him. Kevin Boon is now CEO. Company is over 50 people, so CEO not included. No individual engineer on the AI unit named publicly.

## Email draft
To: Evan Cheng
Subject: AI Engineer reaching out about Mysten's agent trust work

Hi Evan,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Mysten's new AI unit. In October you announced the Verifiable Agent Arbiter with Google Cloud, which keeps an agent's prompts and tool calls in customer storage and puts proofs of them on Walrus, so others can check what the agent did.

I've built a smaller version of that problem: a LangGraph multi-agent system where sensitive actions wait for human approval and every tool call is traced.

Would you be open to a 15-minute chat, or could you point me to the right person on the AI team?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Evan Cheng (268 chars): Hi Evan, I read about the Verifiable Agent Arbiter with Google Cloud and the new AI unit you lead. I built a LangGraph multi-agent system where sensitive actions wait for human approval and every tool call is traced. Would love 15 minutes on Mysten's agent trust work.
- Kostas Chalkias (257 chars): Hi Kostas, your point that agent memory is locked inside platforms stuck with me from the Walrus Memory launch. I'm an AI Engineer at Project 990 building LLM pipelines and agents. If I'd fit Mysten's AI team, would you point me to the right hiring manager?

## Log
- 2026-11-30 researched
