# Material Security
- Site: material.security · Redwood City, CA (Built In lists "Redwood, California") · size 87 employees (Built In) · 1 tech H-1B filings
- What they do: Security for Google Workspace and Microsoft 365 that protects email, files and accounts, including phishing detection and protection for sensitive data sitting in mailboxes.
- Hook: "Securing Agentic Access to Email: Three Planes of Risk" by Abhishek Agrawal (Nov 17, 2026): prompt injection only covers the attack plane; on the data plane "There is no way to grant an agent part of a mailbox: the access model in Gmail or Outlook is all or nothing," so the answer is gating (redacting sensitive messages at rest and requiring human escalation before an agent can read them); on the control plane "The ability to access email is a proxy for identity verification," so password resets and identity emails should need an out-of-band MFA challenge.
- Hook source: https://material.security/resources/securing-agentic-access-to-email-three-planes-of-risk
- Vedant's angle: multi-agent ticket resolution project (LangGraph, FastAPI) where sensitive actions wait for human approval, the same "where must an agent stop and ask" question as Material's gating.

## People
- Chris Park, Co-founder & VP, Engineering (technical co-founder; no CTO listed) · LinkedIn: not found · source: https://material.security/about (email: chris@material.security, Apollo 2026-12-06)
- Abhishek Agrawal, Co-founder & CEO (author of the hook post) · LinkedIn: not found · source: https://material.security/about (email: pending Apollo)
- Notes: Ryan Noon is Co-founder & Chairman. Under 100 people, so the CEO is also a fair target. Size from https://builtin.com/company/material-security.

## Email draft
To: Chris Park <chris@material.security>
Subject: AI Engineer reaching out about Material's agentic email security

Hi Chris,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Material's security for AI agents. In November Abhishek wrote about securing agentic access to email: Gmail and Outlook give an agent all of a mailbox or none of it, so Material gates sensitive messages and requires human escalation before an agent can read them.

I built a multi-agent ticket resolution system with LangGraph and FastAPI where any sensitive action waits for a person to approve it before it runs. Deciding where an agent must stop and ask is the same question your gating answers.

Would you be open to a 15-minute chat about engineering roles at Material?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Chris Park (236 chars): Hi Chris, Abhishek's three planes post made a sharp point: mailbox access is all or nothing, so gating has to happen before the agent reads. I built an agent system where sensitive actions wait for human approval. Would love to connect.
- Abhishek Agrawal (235 chars): Hi Abhishek, your post on agentic access to email was clear, especially email access as a proxy for identity. I'm an AI Engineer at Project 990 and built an agent system with human approval for sensitive actions. Would love to connect.

## Log
- 2026-11-28 researched
- 2026-12-06 email found in Apollo (chris@material.security); subject and opener rewritten to the new rule; Gmail draft created.
- 2026-12-07 email sent (confirmed in Gmail Sent)
- 2026-12-14 follow-up 1 sent to Chris Park
- 2026-12-21 follow-up 2 sent to Chris Park
