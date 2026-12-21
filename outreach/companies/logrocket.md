# LogRocket
- Site: logrocket.com · Boston, MA · size 95 employees (Built In) · 1 tech H-1B filings
- What they do: Session replay and product analytics with Galileo AI, which watches user sessions, feedback and product changes to find the issues that hurt users most.
- Hook: "Introducing self-improving software: LogRocket finds issues, agents fix them" by Matt Arbesfeld (Jun 23, 2026): teams set criteria (severity, surface area, and which kinds of issues they will let an agent take a first pass at), Galileo routes each issue with a debug package to Cursor, Claude Code or Codex, the agent opens a pull request, and humans keep the review and merge, the part that "actually required human judgment." Follow-up: LogRocket plugin for ChatGPT and Codex (Nov 18, 2026).
- Hook source: https://blog.logrocket.com/introducing-self-improving-software/
- Vedant's angle: His multi-agent ticket resolution system (LangGraph, FastAPI, PostgreSQL job queue) routes tickets to agents and requires human approval for sensitive actions, tested on a 60-case golden set. Same shape as auto-dispatch with criteria and a human checkpoint.

## People
- Matt Arbesfeld, CEO & Co-Founder (author of the hook post) · LinkedIn: not found · source: https://blog.logrocket.com/author/mattarbesfeld and https://www.cbinsights.com/company/logrocket/people (email: mata@logrocket.com, Apollo 2026-12-06)
- Ben Edelstein, Founder (blog bio: "Founder @LogRocket, formerly @Google"; current title not confirmed) · LinkedIn: not found · source: https://blog.logrocket.com/@edelstein (email: pending Apollo)
- Notes: No CTO found. Matt is the technical co-founder who writes the product posts, so he is the main contact. Size and HQ from https://builtin.com/company/logrocket (95 total). Founded 2016, 3,000+ customers per https://www.globenewswire.com/news-release/2026/06/23/3316370/0/en/the-era-of-self-improving-software-is-here-logrocket-now-auto-dispatches-coding-agents-to-fix-user-issues.html

## Email draft
To: Matt Arbesfeld <mata@logrocket.com>
Subject: AI Engineer reaching out about LogRocket's agent auto-fix work

Hi Matt,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on LogRocket's self-improving software. In your June post introducing it, teams set the severity, surface area and issue types an agent may take a first pass at, Galileo sends each issue to a coding agent, and people keep the pull request review, the part that "actually required human judgment."

I built a smaller version of that loop: a multi-agent ticket resolution system in LangGraph and FastAPI where agents handle routine tickets, anything sensitive waits for human approval, and a 60-case golden set checks the results.

Would you be open to a 15-minute chat about engineering roles at LogRocket?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Matt Arbesfeld (241 chars): Hi Matt, liked the auto-dispatch post, especially letting teams set which issues an agent gets a first pass at while humans keep the merge. I built a multi-agent ticket system with human approval for sensitive actions. Would love to connect.
- Ben Edelstein (262 chars): Hi Ben, Galileo sending issues straight to coding agents with a debug package is a great idea. I'm an AI Engineer at Project 990 and built a multi-agent ticket resolution system on the side. Would you be open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-28 researched
- 2026-12-06 email found in Apollo (mata@logrocket.com); subject and opener rewritten to the new rule; Gmail draft created.
- 2026-12-07 email sent (confirmed in Gmail Sent)
- 2026-12-14 follow-up 1 sent to Matt Arbesfeld
- 2026-12-21 follow-up 2 sent to Matt Arbesfeld
