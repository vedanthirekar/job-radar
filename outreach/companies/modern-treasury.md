# Modern Treasury
- Site: moderntreasury.com · San Francisco, CA · size ~175 (Unify headcount page; ~79 in engineering) · 15 tech H-1B filings
- What they do: Payments infrastructure for companies that move money: one API, ledger, and reconciliation layer across ACH, wires, RTP, FedNow, cards, and stablecoins.
- Hook: Push-to-card release (Aug 5, 2026): instant payouts to U.S. debit cards over Visa Direct and Mastercard Send; push-to-card and stablecoin-to-fiat payouts run through built-in AML screening, and all payouts share the same API, ledger, and reconciliation tools as ACH and wires. Also a new developer experience with fewer API calls to orchestrate stablecoin workflows.
- Hook source: https://www.moderntreasury.com/newsroom/press-releases/modern-treasury-s-payment-service-provider-launches-a-new-developer-experience-for-instant-push-to
- Vedant's angle: Multi-agent ticket resolution project where sensitive actions wait for human approval (LangGraph, FastAPI, PostgreSQL job queue, 60-case golden test set): controls built into the main path, not bolted on.

## People
- Sam Aarons, Co-founder & CTO · LinkedIn: not found · source: https://ffnews.com/newsarticle/paytech/modern-treasury-announces-the-first-ai-platform-purpose-built-for-payments/ (May 2025 release; still listed as CTO there) (email: sam@moderntreasury.com, Apollo 2026-11-29)
- Matthew Higgins, Software Engineer · LinkedIn: not found · source: https://moderntreasury.com/journal/ai-as-infrastructure-an-engineering-journal-from-modern-treasury (author of "AI as Infrastructure", May 7, 2026) (email: pending Apollo)
- AJ D'Ortenzio, AI Search & Discovery Lead, Modern Treasury · LinkedIn: https://www.linkedin.com/in/ajdortenzio/ · source: Vedant, 2026-11-30 (email: not looked up)
- Jennifer Evans, Recruiting, Modern Treasury · LinkedIn: https://www.linkedin.com/in/jennifer-evans-0127aa9/ · source: Vedant, 2026-11-30 (email: not looked up)
- Dimitri Dadiomov, Co-founder & President, Modern Treasury · LinkedIn: https://www.linkedin.com/in/dadiomov/ · source: Vedant, 2026-11-30 (email: not looked up)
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
- AJ D'Ortenzio (238 chars): Hi AJ, AI search at Modern Treasury caught my eye. I'm an AI Engineer at Project 990 and built a RAG assistant with a SQL search tool at Methix. If you think I'd fit, would you be open to referring me or pointing me to the hiring manager?
- Jennifer Evans (198 chars): Hi Jennifer, I'm an AI Engineer at Project 990 building LLM pipelines and a Flask/React app with role-based access and 180+ tests. I'd love to be considered for engineering roles at Modern Treasury.
- Dimitri Dadiomov (261 chars): Hi Dimitri, the push-to-card launch with AML screening on the same ledger as ACH stood out. I'm an AI Engineer at Project 990 building LLM pipelines and agent systems with human approval steps. Would value 15 minutes, or a pointer to the right engineering lead.

## Log
- 2026-11-29 researched
- 2026-11-29 email found in Apollo; Gmail draft created
- 2026-11-30 added 3 LinkedIn contact(s) from Vedant: AJ D'Ortenzio, Jennifer Evans, Dimitri Dadiomov
- 2026-11-30 email scheduled in Gmail by Vedant (counts as sent; follow-up due 5 business days after it goes out)
- 2026-12-07 follow-up 1 sent to Sam Aarons
- 2026-12-14 follow-up 2 sent to Sam Aarons
