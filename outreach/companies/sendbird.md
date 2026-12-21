# Sendbird
- Site: sendbird.com · San Mateo, CA · size 240 employees (Built In) · 5 tech H-1B filings
- What they do: Chat, voice and video APIs for apps, plus AI customer service agents (the company rebranded its AI product as Delight.ai in November 2025).
- Hook: "Sendbird Client Plugin vs. Other Chat SDK Skills for Claude Code and Codex" by Tez Park (Nov 17, 2026): Sendbird's official coding-agent plugin ships hooks that check the agent's work before a file is written, including a source check that blocks Sendbird API code unless it cites a source, and a destructive-command check that holds CLI `delete`, `revoke` or `deactivate` commands run with `--yes` until the user approves. The post says none of the eight competitor skill repos it checked (Stream, CometChat, Twilio, Agora, TalkJS, PubNub, Ably, LiveKit) had hooks, and that Claude Sonnet 5.5 without the plugin used wrong Sendbird error codes in 3 of 8 runs.
- Hook source: https://sendbird.com/blog/sendbird-client-plugin-vs-chat-sdk-agent-skills
- Vedant's angle: His multi-agent ticket resolution system (LangGraph, FastAPI) holds sensitive actions for human approval and is checked against a 60-case golden test set, the same "stop the agent before it does damage" idea as the plugin's hooks.

## People
- Harry Kim, Co-Founder & Chief Architect (Apollo, 2026-12-06; a third-party profile said CTO) · LinkedIn: https://www.linkedin.com/in/ysharrykim · source: https://siliconvalleyinvestclub.com/companies/sendbird/team/harry-kim/ (email: harry.kim@sendbird.com, Apollo 2026-12-06)
- Tez Park, iOS Engineer (author of the hook post) · LinkedIn: not found · source: https://sendbird.com/blog/sendbird-client-plugin-vs-chat-sdk-agent-skills (email: pending Apollo)
- Notes: John S. Kim is co-founder and CEO (https://www.cmswire.com/the-wire/sendbird-launches-agent-steward-to-bring-full-autonomy-and-ownership-to-ai-customer-experiences/). Harry Kim's CTO title comes from a third-party profile; confirm it is current before sending. Size and HQ from https://builtin.com/company/sendbird.

## Email draft
To: Harry Kim <harry.kim@sendbird.com>
Subject: AI Engineer reaching out about Sendbird's coding agent plugin

Hi Harry,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Sendbird's AI agent tools. In November Tez Park wrote about the Sendbird Client Plugin for Claude Code and Codex. Its hooks block Sendbird API code that doesn't cite a source and hold destructive commands like delete --yes until a person approves, and the post found no hooks in the eight other vendors' repos it checked.

I built a multi-agent ticket resolution system with LangGraph and FastAPI where sensitive actions wait for human approval, and a 60-case golden test set checks how it behaves.

Would you be open to a 15-minute chat about engineering roles at Sendbird?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Harry Kim (230 chars): Hi Harry, the hooks in the Sendbird Client Plugin are a smart call, especially holding destructive CLI commands until a person approves. I build agent systems with human approval steps for sensitive actions. Would love to connect.
- Tez Park (237 chars): Hi Tez, enjoyed your plugin comparison post, especially the 3 of 8 runs with wrong error codes that would still compile. I'm an AI Engineer at Project 990 building LLM pipelines. Open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-28 researched
- 2026-12-06 email found in Apollo (harry.kim@sendbird.com); Apollo title: Co-Founder & Chief Architect (not CTO); subject and opener rewritten to the new rule; Gmail draft created.
- 2026-12-07 email sent (confirmed in Gmail Sent)
- 2026-12-14 follow-up 1 sent to Harry Kim
- 2026-12-21 follow-up 2 sent to Harry Kim
