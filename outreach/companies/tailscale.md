# Tailscale
- Site: tailscale.com · Toronto, ON (per BetaKit; remote-first, US remote roles) · size about 300 employees (BetaKit, Jul 21, 2026, https://betakit.com/tailscale-catches-ai-tailwinds-as-it-nears-40000-paid-business-customers/; Built In lists 146) · 2 tech H-1B filings
- What they do: A WireGuard-based mesh network (tailnet) with identity-based access controls, now expanding into AI governance with Aperture, an AI gateway for models and agents.
- Hook: "Aperture GA" by Remy Guercio (Aug 26, 2026): Aperture is generally available, with new Tailscale and Tailscale SSH MCP endpoints so Aperture and coding agents can add nodes to a tailnet and reach them over Tailscale SSH. Tailscale ACLs apply to Aperture and its agents, the user approves every machine Aperture adds, and all agent actions are logged. Also adds Projects and default tool permissions across chats.
- Hook source: https://tailscale.com/blog/aperture-ga
- Vedant's angle: Multi-agent ticket resolution system (LangGraph, FastAPI) with human approval for sensitive actions and LangSmith tracing: same approve-then-log pattern for agents.

## People
- Avery Pennarun, Co-founder and CEO (technical founder) · LinkedIn: not found · source: https://betakit.com/tailscale-catches-ai-tailwinds-as-it-nears-40000-paid-business-customers/ (email: pending Apollo)
- Remy Guercio, author of the hook post (title not stated on page) · LinkedIn: not found · source: https://tailscale.com/blog/aperture-ga (email: pending Apollo)
- Mike Shaver, VP of Engineering (joined July 2026; ex-Mozilla, Facebook, Shopify) · LinkedIn: not found · source: https://tailscale.com/blog/welcome-mike-shaver (email: pending Apollo)
- Notes: No CTO found. Company is about 300 people, so Mike Shaver is a reasonable alternate To if Avery is too senior. Related Aperture post: https://tailscale.com/blog/aperture-audit-AI-agents (Kevin Purdy, Jun 30, 2026).

## Email draft
To: Avery Pennarun
Subject: Approving every machine Aperture adds

Hi Avery,

Remy Guercio's Aperture GA post covers the new Tailscale and Tailscale SSH MCP endpoints. Coding agents can now add nodes to a tailnet, but the user approves every machine Aperture adds and every agent action is logged.

I built something with the same shape at a much smaller scale: a multi-agent ticket resolution system in LangGraph and FastAPI where sensitive actions wait for a person to approve them, with LangSmith tracing each step. Today I'm an AI Engineer at Project 990, running LLM pipelines over IRS filings for 175,000+ nonprofits.

Would you be open to a 15-minute chat about engineering roles at Tailscale?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Avery Pennarun (266 chars): Hi Avery, the Aperture GA design where agents can add tailnet nodes but a person approves every machine is a smart line to draw. I built a LangGraph agent system with human approval for sensitive actions, and I'm an AI Engineer at Project 990. Would love to connect.
- Remy Guercio (249 chars): Hi Remy, enjoyed your Aperture GA post, especially the Tailscale SSH MCP endpoint with user approval for each new machine. I'm an AI Engineer at Project 990 building LLM and agent pipelines. Open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-28 researched
