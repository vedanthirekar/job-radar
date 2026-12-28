# Poolside
- Site: poolside.ai · San Francisco, CA (founded there; globally remote with offices incl. Paris and London) · size unknown total (Eiso Kant cited fewer than 70 researchers plus about 35 more engineers in a July 2026 interview, per https://latent.space/wiki/poolside-ai-2ab553b6/) · 2 tech H-1B filings
- What they do: Trains its own frontier coding models (the Laguna family, open-weight and API) plus agent tooling for software engineering, built on an internal "Model Factory" platform.
- Hook: "Introducing Laguna S 2.1" (Jul 21, 2026): a 118B-total, 8B-active MoE open-weight coding model (OpenMDW-1.1, up to 1M context). Pre-training started May 22, 2026 on 4,096 H200s and it went from start of training to launch in under nine weeks. First Laguna model with RL in FP8; RL ran rollouts across several agent harnesses to reduce overfitting to one scaffold, over 409k environments. Terminal-Bench 2.1 70.2%, SWE-Bench Pro 59.4. Pengming Wang, Co-head of Applied Research, is quoted.
- Hook source: https://poolside.ai/blog/introducing-laguna-s-2-1
- Vedant's angle: Project 990 LLM pipeline on a GPU cluster running open models (Mistral, Gemma) with an LLM-as-judge layer; closest match to a model-building company's eval and data work.

## People
- Eiso Kant, Co-founder and co-CEO (was CTO as of Dec 2024; described as co-CEO in July 2026 Latent Space interview) · LinkedIn: not found · source: https://latent.space/wiki/eiso-kant-1933835e/ (email: eiso@pic.inc, Apollo 2026-12-07)
- Pengming Wang, Co-head of Applied Research (quoted in the hook post) · LinkedIn: not found · source: https://poolside.ai/blog/introducing-laguna-s-2-1 (email: pending Apollo)
- Notes: Jason Warner is the other co-founder (ex-GitHub CTO), title at Poolside not confirmed. No current CTO found. Size is technical staff only, not total headcount.

## Email draft
To: Eiso Kant <eiso@pic.inc>
Subject: AI Engineer reaching out about Poolside's Laguna models

Hi Eiso,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Poolside's Laguna models. In July Poolside released Laguna S 2.1, and the post describes running RL rollouts across several agent harnesses so the model doesn't overfit to one scaffold, going from the start of pre-training to launch in under nine weeks.

I run an LLM pipeline on a GPU cluster that writes mission statements for 175,000+ nonprofits from IRS filings with open models like Mistral and Gemma, and an LLM-as-judge layer decides which outputs ship and which go back for another pass.

Would you be open to a 15-minute chat about engineering roles at Poolside, or could you point me to the right person?

## LinkedIn notes
- Eiso Kant (253 chars): Hi Eiso, the Laguna S 2.1 detail about RL rollouts across several agent harnesses to avoid overfitting one scaffold was great. I'm an AI Engineer at Project 990 running open models with an LLM-as-judge layer over 175,000+ outputs. Would love to connect.
- Pengming Wang (253 chars): Hi Pengming, enjoyed the Laguna S 2.1 post, especially going from pre-training to launch in under nine weeks. I'm an AI Engineer at Project 990 running open-model LLM pipelines on a GPU cluster. Open to connecting, and maybe a referral if there's a fit?

## Log
- 2026-11-28 researched
- 2026-12-07 email found in Apollo (eiso@pic.inc); Apollo has only eiso@pic.inc (Poolside Infrastructure Company, catch-all, unverified); draft left unscheduled for Vedant to decide; draft rewritten to the current rules; Gmail draft created, NOT scheduled.
- 2026-12-10 email sent (confirmed in Gmail Sent)
- 2026-12-21 follow-up 1 sent to Eiso Kant
- 2026-12-28 follow-up 2 sent to Eiso Kant
