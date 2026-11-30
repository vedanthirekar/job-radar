# Founder outreach

Cold outreach to small companies (roughly under 500 people, ideally under 200) that have filed H-1Bs for tech roles in 2025 or 2026, whether or not they have a job posted.

Everything about this lives in this folder, not in any chat. Any new chat can pick up from here.

## Files

| File | What it is |
| --- | --- |
| `targets.csv` | Every candidate company. `status` is blank (not started), `researched`, `skipped`, `drafted`, `sent`, `replied`, `interview`, `no` |
| `people.csv` | One row per person across all companies: email (found / not found / not looked up), email outreach (Gmail draft, scheduled, sent with date), follow-up, LinkedIn status (no note, note ready, sent with date, accepted), reply. This is the master record of who was contacted and how. |
| `companies/<slug>.md` | One file per company: what they do, the specific hook, people to contact, the email and LinkedIn drafts, and a log of what happened |
| `batches/<date>.md` | Each night's research batch: the list of companies ready for emails the next morning |

## Daily flow

1. **Night (automatic):** a scheduled task researches the next 20 companies, writes their files and a batch file, and marks them `researched`.
2. **Morning (Vedant, 1 message):** open a new chat and say "enrich today's founder batch". Claude confirms the Apollo credit cost once, gets work emails (1 credit per person), puts every email in Gmail as a draft, and marks the companies `drafted`.
3. **Vedant:** reads each draft, sends it (or schedules it for 8 to 9 am in the recipient's time zone), sends the LinkedIn notes, and says "sent" so status becomes `sent`.
4. **Replies:** the twice-daily inbox check flags replies. Update the company file's log and `targets.csv`.

**Apollo limits (found 2026-11-29):** the Apollo plan is Free. The API enrichment endpoints (people match, bulk match, people search, agent tasks) are blocked, so emails are revealed in the Apollo web app (People search, "Access email") through Chrome. The Free plan allows 10 verified email reveals per day, so each batch of 25 takes about 3 days. Searching "Lastname Company" finds people more often than the full name.

## Keeping people.csv current

Every change to a person goes into `people.csv` in the same commit as the company file: new person added, email found or not, draft created, scheduled, sent, follow-up, LinkedIn note sent, accepted, reply. Use dates (YYYY-MM-DD). `targets.csv` stays the company-level status; a company is `sent` once any email to it is scheduled or sent. To confirm what actually went out, search Gmail `in:sent` and `in:scheduled` for the address.

## Writing rules

- Subject: say plainly that this is outreach and what it is about, so it makes sense before the email is opened. Pattern: "AI Engineer reaching out about <Company>'s <specific team or work>". Under 10 words. No hook-only or clever subjects (bad: "Approving each agent action on Hermes 2", "Cost per correct answer in the Highlights post").
- First sentence: who Vedant is and why he is writing, e.g. "I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on <specific team or work>." Then the specific, real thing about the company or person (a launch, a post, a product decision). Nothing generic.
- Make every reference make sense on its own. Say what the thing is and when, in plain words ("In September you added Highlights to the Web Search API, which returns..."), not just its name ("the Highlights post"). The reader may not know which post or launch you mean.
- Credit a post or quote to the right person. If the recipient didn't write it, say "the <name> post" or "<author>'s post", not "your post".
- One relevant piece of Vedant's work, in plain words. No achievement lists, no boasting, no sales pitch.
- Present Project 990 as his job: "AI Engineer at Project 990".
- One ask: a 15-minute chat, or the right person to talk to. Engineers get a referral ask.
- Close with: "I'm on STEM OPT, so no visa sponsorship is needed for up to three years."
- About 90 to 120 words. No em dashes. LinkedIn notes up to 300 characters.
- Never send anything. Drafts only.
