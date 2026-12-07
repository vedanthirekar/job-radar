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
2. **Morning (Vedant, 1 message):** open a new chat and say "enrich today's founder batch". Claude picks the next 10 people in batch order (oldest batch first, skipping anyone already looked up), confirms once (Apollo reveals plus the send time), reveals work emails in Apollo through Chrome, creates each email as a Gmail draft with Vedant's Gmail signature, then schedules every draft in Gmail (Chrome) for **1:23 pm Eastern on the next weekday** (Friday, Saturday and Sunday runs go out Monday). All drafts in a batch share the same send time. Companies become `sent` with the scheduled date.
3. **Vedant:** can review or cancel anything in Gmail's Scheduled folder before it goes out, and sends the LinkedIn notes.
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
- One ask, always ending with the fallback: "Would you be open to a 15-minute chat about <...>, or could you point me to the right person?" Engineers get a referral ask.
- No STEM OPT or visa line, and no typed name or website line. The email ends with the ask; Gmail adds Vedant's default signature (Regards, name, website, phone) through the draft tool's include-signature option.
- Layout: the body starts on the line right after "Hi <name>," with no blank line in between. Keep one blank line between body paragraphs.
- About 90 to 120 words. No em dashes. LinkedIn notes up to 300 characters.
- Never send immediately. Emails go out only through Gmail's Schedule send at the batch time above, after Vedant's one confirmation for that batch.
- Older company files may still have drafts in the old format (hook-only subject, STEM OPT line, typed signature). Fix them to these rules when creating the Gmail draft.

## Follow-ups (automatic)

A scheduled task ("Founder outreach follow-ups") runs Monday, Tuesday and Wednesday at about 1:30 pm Eastern and sends follow-ups directly from Gmail as replies in the original thread, with Vedant's Gmail signature. No browser needed.

- Only founder-outreach emails: addresses in `people.csv` that have an email, confirmed as actually sent in Gmail (`in:sent to:<address>`). The send date comes from Gmail.
- Two follow-ups per person, then stop.
- Follow-up 1 goes the week after the original was sent (weeks run Monday to Sunday): sent Monday or Tuesday → next Monday; Wednesday or Thursday → next Tuesday; Friday, Saturday or Sunday → next Wednesday.
- Follow-up 2 goes one week after follow-up 1, on the same weekday.
- If a run was missed, anything overdue goes out on the next run.
- Skip anyone who replied (in the thread or in a new email from their address), anyone whose email bounced, and any company marked `replied`, `interview` or `no`. Out-of-office auto-replies don't count as replies. A real reply sets the company to `replied` and gets flagged to Vedant.
- Follow-up 1 text:
  "Hi <first name>,
  Just following up on my email from last week about <Company>'s <work>. Would you have 15 minutes for a quick chat, or could you point me to the right person?"
- Follow-up 2 text:
  "Hi <first name>,
  Checking in once more on my note about <Company>'s <work>. Would you have 15 minutes sometime soon, or could you point me to the right person?"
- <work> is the short phrase from the original subject ("AI Engineer reaching out about <Company>'s <work>"). For older hook-style subjects, use a short plain phrase for the same work from the company file.
- Record in `people.csv` `followup` ("FU1 sent YYYY-MM-DD; FU2 sent YYYY-MM-DD") and a Log line in the company file. Commit and push.
