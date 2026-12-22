# Stream
- Site: getstream.io · Boulder, CO (also Amsterdam) · size 140 employees (Built In Colorado, https://www.builtincolorado.com/company/stream) · 2 tech H-1B filings
- What they do: APIs and SDKs for in-app chat, activity feeds, video and moderation, plus Vision Agents, an open-source Python framework for real-time voice and video AI agents.
- Hook: "How to Build an AI Voice Agent with Python and WebRTC: Step-by-Step Guide" by Sarah Lindauer (Aug 21; year not printed on the page, but it uses Vision Agents, which launched Oct 17, 2025, so it is Aug 21, 2026). Uses Stream WebRTC, Deepgram STT, Gemini, ElevenLabs and Silero VAD; lays out a latency budget (transport 30 to 70 ms, STT plus turn detection 100 to 300 ms, LLM first token 200 to 500 ms, TTS first byte 100 to 300 ms) aimed at a reply gap under about one second; `eager_turn_detection=True` starts the LLM speculatively; barge-in stops TTS and flushes queued audio.
- Hook source: https://dev.to/getstreamhq/how-to-build-an-ai-voice-agent-with-python-and-webrtc-step-by-step-guide-5ge4 (cross-post; original at https://getstream.io/blog/build-ai-voice-agent/, not fetched). Vision Agents launch date: https://www.prweb.com/releases/stream-launches-vision-agents-first-open-platform-video-first-sdk-for-real-time-vision-ai-302587218.html
- Vedant's angle: Methix AI assistant (Azure OpenAI, LangChain, tools) where routing simple requests to a cheaper model cut costs about 20%: the same per-turn model and cost tradeoffs a voice agent framework deals with.

## People
- Tommaso Barbugli, Co-founder and CTO · LinkedIn: not found · source: https://hackernoon.com/thierry-schellenbach-co-founded-stream-after-struggling-to-scale-activity-feeds (email: tommaso@getstream.io, Apollo 2026-12-07)
- Sarah Lindauer, author of the hook post (title not stated on page) · LinkedIn: not found · source: https://dev.to/getstreamhq/how-to-build-an-ai-voice-agent-with-python-and-webrtc-step-by-step-guide-5ge4 (email: pending Apollo)
- Notes: Thierry Schellenbach is Co-founder and CEO (same hackernoon source). Sarah writes many Stream posts and may be content/devrel rather than an engineer; skip her LinkedIn note if so. getstream.io blog pages were blocked during research, so the hook was read on the dev.to cross-post.

## Email draft
To: Tommaso Barbugli <tommaso@getstream.io>
Subject: AI Engineer reaching out about Stream's Vision Agents work

Hi Tommaso,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Vision Agents. In August Sarah Lindauer's voice agent guide laid out a clear latency budget across transport, speech-to-text, the LLM's first token and text-to-speech, aimed at a reply gap under about a second. Starting the LLM early with eager turn detection is a neat way to win time back.

At Methix I built an AI assistant for music artists with Azure OpenAI and LangChain, and sending simple requests to a cheaper model cut our Azure costs about 20%.

Would you be open to a 15-minute chat about engineering roles at Stream, or could you point me to the right person?

## LinkedIn notes
- Tommaso Barbugli (276 chars): Hi Tommaso, the latency budget in Stream's Vision Agents voice guide was really clear, and eager_turn_detection is a smart trick. I'm an AI Engineer at Project 990 and built a LangChain assistant at Methix that routed simple requests to a cheaper model. Would love to connect.
- Sarah Lindauer (251 chars): Hi Sarah, your guide on building a voice agent with Python and WebRTC was great, especially the per-stage latency budget. I'm an AI Engineer at Project 990 building LLM pipelines. Would you be open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-28 researched
- 2026-12-07 email found in Apollo (tommaso@getstream.io); draft rewritten to the current rules; Gmail draft scheduled for 2026-12-08 13:23 ET.
- 2026-12-15 follow-up 1 sent to Tommaso Barbugli
- 2026-12-22 follow-up 2 sent to Tommaso Barbugli
