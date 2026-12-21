# Semgrep
- Site: semgrep.dev · San Francisco, CA · size about 282 employees as of June 2026 (Revelio Labs) · 10 tech H-1B filings
- What they do: Code security tools (static analysis, supply chain and secrets scanning) that now also check and fix code written by AI coding agents.
- Hook: "What Shipped in October: Self-Serve Semgrep Guardian and Incident-First Advisories" by Cathy Polinsky (Nov 3, 2026): Guardian now works with Codex as well as Claude Code, scans in the background and passes results to the agent when ready, and if the agent has already stopped, Guardian wakes it to fix the findings. It also checks local runtimes at the start of each session and stops with an error if affected by PHP2Shell.
- Hook source: https://semgrep.dev/blog/2026/what-shipped-october-2026/
- Vedant's angle: Project 990's LLM-as-judge layer checks each generated mission statement and sends weak ones back for another pass, the same check-then-send-back loop Guardian runs on agent code.

## People
- Cathy Polinsky, Co-CTO & VP of Engineering (author of the hook post) · LinkedIn: not found · source: https://www.businesswire.com/news/home/20260506373682/en/ (email: cathy@semgrep.com, Apollo 2026-12-06)
- Milan Williams, author of "Introducing Semgrep Guardian" and "The Fastest Fix is the One Never Committed" (Nov 12, 2026); title not stated on page · LinkedIn: not found · source: https://semgrep.dev/blog/we-have-mythos-at-home (blog index) (email: pending Apollo)
- Notes: Drew Dennison is co-founder and Co-CTO, Isaac Evans is CEO (same Business Wire release). Size from https://www.reveliolabs.com/companies/semgrep/employees.

## Email draft
To: Cathy Polinsky <cathy@semgrep.com>
Subject: AI Engineer reaching out about Semgrep's Guardian work

Hi Cathy,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Semgrep Guardian. In your November post on what shipped in October, Guardian scans in the background and, if the coding agent has already stopped, wakes it up to fix what it found. That makes security review part of the agent's loop instead of a report someone reads later.

My LLM pipeline writes mission statements for 175,000+ nonprofits from IRS filings, and an LLM-as-judge layer checks each one and sends weak outputs back for another pass.

Would you be open to a 15-minute chat about engineering roles at Semgrep?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Cathy Polinsky (225 chars): Hi Cathy, Guardian waking a stopped agent to fix its findings was my favorite line in the October release notes. I run an LLM-as-judge layer that sends weak outputs back for another pass at Project 990. Would love to connect.
- Milan Williams (236 chars): Hi Milan, enjoyed your posts on Semgrep Guardian and catching issues before they're committed. I'm an AI Engineer at Project 990 building LLM pipelines with an evaluation layer. Open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-28 researched
- 2026-12-06 email found in Apollo (cathy@semgrep.com); Apollo title: Co-CTO and SVP of Engineering; subject and opener rewritten to the new rule; Gmail draft created.
- 2026-12-07 email sent (confirmed in Gmail Sent)
- 2026-12-14 follow-up 1 sent to Cathy Polinsky
- 2026-12-21 follow-up 2 sent to Cathy Polinsky
