# Corelight
- Site: corelight.com · San Francisco, CA · size ~180 (Built In SF) · 13 tech H-1B filings
- What they do: Network detection and response (Open NDR) built on the open-source Zeek engine, with an agentic AI suite (Agentic Triage) that investigates SOC alerts and gathers evidence.
- Hook: In an Oct 21, 2026 Help Net Security video interview, Field CTO Vince Stoffer said teams using agentic triage report faster work and fewer false positives, and that a person should stay in the loop before AI agents take blocking or response actions. Background: Agentic Triage launched Mar 18, 2026; on Jun 17, 2026 Corelight added passive classification of 180+ AI services and LLM endpoints seen on the network (Vijit Nair quoted).
- Hook source: https://helpnetsecurity.com/2026/10/21/bringing-ai-into-the-soc-video (also https://corelight.com/company/newsroom/press-releases/2026-06-17-corelight-extends-industry-leading-ground-truth-data-to-every-asset-and-ai-service-on-the-network-building-the-foundation-for-ai-resilient-defense)
- Vedant's angle: Multi-agent ticket resolution project (LangGraph, FastAPI) where agents investigate but sensitive actions wait for human approval, the same rule Stoffer argues for. Secondary: IU independent study on RL agents for CAGE Challenge 4 (multi-agent cyber defense simulation).

## People
- Steve Smoot, Chief Technology Officer · LinkedIn: not found · source: https://corelight.com/company/leadership (email: not looked up)
- Vince Stoffer, Field CTO · LinkedIn: not found · source: https://helpnetsecurity.com/2026/10/21/bringing-ai-into-the-soc-video and https://www.crunchbase.com/person/vincent-stoffer (email: not looked up)
- Notes: Brian Dye is CEO. Co-founders Gregory Bell (Chief Strategy Officer) and Vern Paxson (Chief Scientist). Rajiv Taneja is Chief Development Officer; Ali Islam leads Corelight Labs.

## Email draft
To: Steve Smoot
Subject: AI Engineer reaching out about Corelight's Agentic Triage work

Hi Steve,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Corelight's Agentic Triage. In an October 21 Help Net Security interview, Vince Stoffer said a person should stay in the loop before AI agents take blocking or response actions.

I made the same call in a multi-agent ticket resolution system I built with LangGraph and FastAPI: agents investigate and propose fixes, but sensitive actions wait for human approval.

Would you be open to a 15-minute chat, or could you point me to whoever hires for the Agentic Triage team?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Steve Smoot (254 chars): Hi Steve, Vince Stoffer's point that a person should approve before AI agents block anything matches how I built a LangGraph multi-agent system: sensitive actions wait for human approval. I'd love 15 minutes to hear about Corelight's Agentic Triage work.
- Vince Stoffer (265 chars): Hi Vince, your Help Net Security interview on keeping a human in the loop before agents block traffic stuck with me. I trained RL agents for CAGE Challenge 4, a cyber defense simulation, at IU. If I'd fit Corelight's AI work, would you point me to the right person?

## Log
- 2026-11-30 researched
