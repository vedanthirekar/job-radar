# WorkOS
- Site: workos.com · San Francisco, CA · size 48 (Built In, may be out of date) · 3 tech H-1B filings
- What they do: APIs that make apps enterprise-ready: SSO, SCIM directory sync, AuthKit login, audit logs, and now auth for AI agents and MCP servers.
- Hook: "Scaling events and webhooks: from sync to async, in order" by Yong Wang (Nov 24, 2026): outbox table plus CDC onto Kinesis and SQS FIFO queues; each event's ordering key is its "dependency root" (membership events key on the user, not the group, to avoid a hot key); idempotent capture worker claims the event ID first.
- Hook source: https://workos.com/blog/events-webhooks-sync-to-async-in-order
- Vedant's angle: multi-agent ticket resolution project built on FastAPI with a PostgreSQL job queue (retries, idempotency).

## People
- Michael Grinich, CEO · LinkedIn: not found · source: https://sacra.com/research/michael-grinich-workos-enterprise-ready-at-launch/ (email: not found in Apollo, 2026-12-06)
- Yong Wang, Engineer (author of the events and webhooks post; title not shown) · LinkedIn: not found · source: https://workos.com/blog/events-webhooks-sync-to-async-in-order (email: yong.wang@workos.com)
- Notes: No CTO found. CEO chosen because Built In lists under 50 people.

## Email draft
To: Yong Wang <yong.wang@workos.com>
Subject: AI Engineer reaching out about WorkOS's events and webhooks

Hi Yong,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on WorkOS's platform engineering. Your November 24 post on moving events and webhooks from sync to async had a detail I liked: each event's ordering key is its "dependency root," so a membership event keys on the user instead of the group to avoid a hot key.

On the side I built a multi-agent ticket system on FastAPI that runs its work through a PostgreSQL job queue.

If you think I'd be a fit, would you be open to referring me, or could you point me to the right person?

(Gmail signature added automatically.)

## LinkedIn notes
- Michael Grinich (240 chars): Hi Michael, Yong Wang's post on keying WorkOS events by dependency root was a great read. I'm an AI Engineer at Project 990 and built a multi-agent system on a PostgreSQL job queue. Would love to connect and hear how WorkOS hires engineers.
- Yong Wang (250 chars): Hi Yong, your post on moving WorkOS events to async while keeping order was great, especially keying memberships on the user to dodge hot keys. I'm an AI Engineer at Project 990. Would you be open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-27 researched
- 2026-12-06 enrichment: no Apollo match for Michael Grinich at WorkOS
- 2026-12-06 Michael Grinich LinkedIn note rewritten (old one claimed something Vedant never said)
- 2026-12-08 email found in Apollo for Yong Wang (yong.wang@workos.com); draft rewritten for Yong to current rules; scheduled in Gmail for 2026-12-09 1:23 pm ET
- 2026-12-15 follow-up 1 sent to Yong Wang
- 2026-12-22 follow-up 2 sent to Yong Wang
