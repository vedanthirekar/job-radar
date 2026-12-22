# Render
- Site: render.com · San Francisco, CA · size 234 employees (TipRanks, Nov 2026) · 6 tech H-1B filings
- What they do: A cloud platform for deploying web services, databases, workflows, and now isolated sandboxes for AI agents.
- Hook: "Introducing Render Sandboxes: A computer for every agent" (Nov 4, 2026): each sandbox is its own Firecracker microVM, ready in under a second, snapshotted and suspended after 15 idle minutes, with per-sandbox network policy and credential brokering (early access) that keeps API keys out of the sandbox entirely.
- Hook source: https://render.com/blog/introducing-render-sandboxes
- Vedant's angle: Multi-agent ticket resolution side project where agents act freely but sensitive actions wait for human approval, the same "where does the trust boundary sit" question as credential brokering.

## People
- Anurag Goel, Founder & CEO (technical founder; no CTO found) · LinkedIn: not found · source: https://www.cbinsights.com/company/render-1/people (email: not found in Apollo, 2026-12-06)
- Yaroslav Borets, Engineer (co-author of the Sandboxes launch post; title not stated on page) · LinkedIn: not found · source: https://render.com/blog/introducing-render-sandboxes (email: yaroslav.borets@render.com)
- Notes: Company is over 50 people and no CTO was found, so the email goes to the founder. Other Sandboxes authors: Ammar Aijazi, Azzam Aijazi. Mac McCarthy wrote "How Render Workflows powers our internal data pipeline" (Aug 25, 2026), a possible backup contact.

## Email draft
To: Yaroslav Borets <yaroslav.borets@render.com>
Subject: AI Engineer reaching out about Render Sandboxes

Hi Yaroslav,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Render's agent infrastructure. In the November 4 post introducing Render Sandboxes, which you co-wrote, the detail I kept coming back to was credential brokering: code in the sandbox sends requests without keys, and a broker outside adds them, so a prompt injection can't leak them.

On the side I built a multi-agent ticket system with LangGraph and FastAPI where agents act on their own, but any sensitive action waits for a human to approve it.

Would you be open to a 15-minute chat, or could you point me to the right person?

(Gmail signature added automatically.)

## LinkedIn notes
- Anurag Goel (218 chars): Hi Anurag, keeping API keys out of the sandbox entirely with credential brokering is a smart line to draw for agents. I built a multi-agent system where sensitive actions wait for human approval. Would love to connect.
- Yaroslav Borets (245 chars): Hi Yaroslav, enjoyed the Render Sandboxes launch post, especially runtime snapshots and per-sandbox network policy. I'm an AI Engineer at Project 990 building LLM pipelines. Would you be open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-27 researched
- 2026-12-06 enrichment: no Apollo match for Anurag Goel at Render
- 2026-12-08 email found in Apollo for Yaroslav Borets (yaroslav.borets@render.com); draft rewritten for Yaroslav to current rules; scheduled in Gmail for 2026-12-09 1:23 pm ET
- 2026-12-15 follow-up 1 sent to Yaroslav Borets
- 2026-12-22 follow-up 2 sent to Yaroslav Borets
