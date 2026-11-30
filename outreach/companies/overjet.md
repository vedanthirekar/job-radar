# Overjet
- Site: overjet.com · San Mateo, CA (press dateline; Built In lists Palo Alto) · size ~210 (Built In; ~90 in product and tech) · 13 tech H-1B filings
- What they do: Dental AI: FDA-cleared X-ray analysis for dentists, plus AI agents for practice admin (Ivy, an insurance coordinator) and for insurance carriers.
- Hook: Jetfuel launch (Nov 17, 2026): an agentic platform with AI teammates for insurance carriers that works inside legacy systems. Carrier staff keep underwriting, coverage, payment and denial decisions; exceptions go to a person with evidence attached, and every agent action is logged with its reasoning. Live with dental carriers, now open to life and disability, vision, and P&C.
- Hook source: https://www.healthcaredive.com/press-release/20261113-overjet-announces-jetfuel-an-ai-system-for-insurance-operations-1/
- Vedant's angle: Multi-agent ticket resolution project (LangGraph, FastAPI, PostgreSQL job queue, human approval for sensitive actions, LangSmith tracing, 60-case golden test set): the same human-in-the-loop, logged-reasoning pattern.

## People
- Bjorn Freeman-Benson, PhD, CTO (announced Apr 18, 2023; not confirmed current in 2026) · LinkedIn: not found · source: https://www.overjet.com/blog/overjet-welcomes-bjorn-freeman-benson-as-chief-technology-officer (email: not found yet, 2026-11-29)
- Notes: Wardah Inam, PhD, is founder and CEO (quoted in the Jetfuel release). No engineering manager found publicly.

## Email draft
To: Bjorn Freeman-Benson
Subject: Jetfuel's exception path

Hi Bjorn,

Jetfuel's design caught my eye: carrier staff keep the coverage and denial decisions, exceptions go to a person with the evidence attached, and every agent action is logged with its reasoning. That review path is the part I'd most like to work on.

I built a small version of the pattern in a multi-agent ticket resolution system with LangGraph and FastAPI: a PostgreSQL job queue, human approval before sensitive actions, LangSmith tracing, and a 60-case golden test set to catch regressions. Day to day I'm an AI Engineer at Project 990, running an LLM pipeline over IRS filings.

Would you be open to a 15-minute chat, or could you point me to the right engineering lead for Jetfuel?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Bjorn Freeman-Benson (250 chars): Hi Bjorn, I liked that Jetfuel logs every agent action with its reasoning and sends exceptions to a person with evidence. I built a LangGraph agent system with human approval and a golden test set, and would like to learn how Overjet hires engineers.

## Log
- 2026-11-29 researched
- 2026-11-29 enrichment: Apollo shows him at Polar Sky now, so he has likely left Overjet. Find the current CTO or engineering lead before emailing.
