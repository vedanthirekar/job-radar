# Rescale
- Site: rescale.com · San Francisco, CA · size ~250 (Y Combinator profile) · 8 tech H-1B filings
- What they do: A cloud platform for engineering simulation and HPC, now adding AI agents and AI physics (surrogate models) for R&D teams building aircraft, vehicles, and reactors.
- Hook: Expanded agentic digital engineering (Nov 10, 2026) with Agentic Projects, where teams set context, skills, tools, and guardrails for reusable agent workflows. With Kairos Power and ORNL, agentic simulation workflows for the Hermes 2 reactor have engineers approve each agent action. Also added Rescale MCP on the Claude and Codex directories and persistent memory for the Edison agent.
- Hook source: https://www.webull.com/news/15900120335183872 (PR Newswire release)
- Vedant's angle: Multi-agent ticket resolution project (LangGraph, FastAPI) with human approval for sensitive actions and a 60-case golden test set: the same approve-each-action pattern Kairos uses.

## People
- Adam McKenzie, Co-founder & CTO · LinkedIn: not found · source: https://www.ycombinator.com/companies/rescale and https://crunchbase.com/person/adam-mckenzie (email: adam@rescale.com, Apollo 2026-11-29)
- Jacob Surber, Vice President of Product · LinkedIn: not found · source: https://www.webull.com/news/15900120335183872 (email: pending Apollo)
- Notes: Joris Poort is Founder and CEO. No individual engineer found publicly; the release mentions "Rescale AI developer engineers" supporting Kairos.

## Email draft
To: Adam McKenzie
Subject: Approving each agent action on Hermes 2

Hi Adam,

One line in the November release stood out: on the Kairos Hermes 2 workflows, engineers approve each agent action. For reactor simulation that seems like the right default, and Agentic Projects with set tools and guardrails looks built around it.

I built a smaller version of that pattern in a multi-agent ticket resolution system with LangGraph and FastAPI. Sensitive actions wait for human approval, and a 60-case golden test set checks that agents pick the right tool before anything runs. I'd like to do that work where a wrong step costs a real simulation run.

Would you be open to a 15-minute chat, or could you point me to whoever hires on the agents team?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Adam McKenzie (255 chars): Hi Adam, the Hermes 2 detail where engineers approve each agent action stood out in the November release. I built a LangGraph multi-agent system with human approval for sensitive steps and a golden test set. Would love 15 minutes on Rescale's agents work.
- Jacob Surber (243 chars): Hi Jacob, your point that agents for aircraft and reactors must deliver reliable results stuck with me. I build LLM agents with human approval steps and eval sets. If I'd fit Rescale, would you point me to the right hiring manager or refer me?

## Log
- 2026-11-29 researched
- 2026-11-29 email found in Apollo; Gmail draft created
