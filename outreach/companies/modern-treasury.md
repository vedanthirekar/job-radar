# Modern Treasury
- Site: moderntreasury.com · San Francisco, CA · size ~175 (Unify headcount page; ~79 in engineering) · 15 tech H-1B filings
- What they do: Payments infrastructure for companies that move money: one API, ledger, and reconciliation layer across ACH, wires, RTP, FedNow, cards, and stablecoins.
- Hook: Push-to-card release (Aug 5, 2026): instant payouts to U.S. debit cards over Visa Direct and Mastercard Send; push-to-card and stablecoin-to-fiat payouts run through built-in AML screening, and all payouts share the same API, ledger, and reconciliation tools as ACH and wires. Also a new developer experience with fewer API calls to orchestrate stablecoin workflows.
- Hook source: https://www.moderntreasury.com/newsroom/press-releases/modern-treasury-s-payment-service-provider-launches-a-new-developer-experience-for-instant-push-to
- Vedant's angle: Multi-agent ticket resolution project where sensitive actions wait for human approval (LangGraph, FastAPI, PostgreSQL job queue, 60-case golden test set): controls built into the main path, not bolted on.

## People
- Sam Aarons, Co-founder & CTO · LinkedIn: not found · source: https://ffnews.com/newsarticle/paytech/modern-treasury-announces-the-first-ai-platform-purpose-built-for-payments/ (May 2025 release; still listed as CTO there) (email: sam@moderntreasury.com, Apollo 2026-11-29)
- Matthew Higgins, Software Engineer · LinkedIn: not found · source: https://moderntreasury.com/journal/ai-as-infrastructure-an-engineering-journal-from-modern-treasury (author of "AI as Infrastructure", May 7, 2026) (email: pending Apollo)
- Notes: CEO is now Matt Marcus (co-founder), per the Aug 5 and Oct 5, 2026 releases. Oct 5, 2026: applied to the OCC for a national trust bank charter (https://www.moderntreasury.com/newsroom/press-releases/modern-treasury-applies-to-establish-national-trust-bank).

## Email draft
To: Sam Aarons
Subject: Push-to-card and the built-in AML checks

Hi Sam,

I read the August release on push-to-card payouts over Visa Direct and Mastercard Send. The detail I liked was that card and stablecoin-to-fiat payouts get the built-in AML screening and use the same API, ledger, and reconciliation as ACH and wires, with fewer calls to set up a stablecoin flow.

I like that kind of design: one path, with the checks built in. In a side project I built a multi-agent ticket system on FastAPI and PostgreSQL where any sensitive action waits for a human to approve it, tested against a 60-case golden set.

Would you be open to a 15-minute chat, or could you point me to the right person on the engineering side?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Sam Aarons (250 chars): Hi Sam, the August push-to-card release stood out: card and stablecoin payouts on the same ledger and AML checks as ACH. I build agent systems where sensitive actions wait for human approval and would like to hear how Modern Treasury hires engineers.
- Matthew Higgins (264 chars): Hi Matthew, your AI as Infrastructure post on querying Datadog, GitHub, Linear and Snowflake through one interface with scoped permissions was great. I build LLM pipelines as an AI Engineer at Project 990. Would you be open to referring me for an engineering role?

## Log
- 2026-11-29 researched
- 2026-11-29 email found in Apollo; Gmail draft created
