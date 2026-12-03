# Zefr
- Site: zefr.com · Los Angeles, CA · size ~201-500 (Signalbase listing) · 8 tech H-1B filings
- What they do: AI that classifies video, image, audio and text content on platforms like YouTube, TikTok and Meta so advertisers can measure and avoid placements next to unsafe or unsuitable content.
- Hook: Jon Morra (Chief AI Officer) wrote an AdExchanger column on Aug 24, 2026, "Marketers, The Free Token Lunch Is Over. Is Your Stack Ready?", arguing that teams should match model size to the task instead of sending every task to the biggest model. He used brand safety calls ("Is this video suitable for a family-friendly campaign?") as examples of simpler tasks, said "Lightweight models excel on simpler tasks", and said his team studied cost-of-pass for when to trust model outputs or escalate to costlier human review. Newer context: on Nov 11, 2026 Zefr extended brand safety, suitability, viewability and IVT measurement to CapCut and TikTok TopView (Richard Raddon, co-founder and co-CEO, quoted).
- Hook source: https://adexchanger.com/data-driven-thinking/marketers-the-free-token-lunch-is-over-is-your-stack-ready/ (Nov launch: https://ppc.land/capcut-and-tiktok-topview-ads-gain-4-zefr-ad-quality-measurements/)
- Vedant's angle: At Methix he cut Azure OpenAI costs about 20% by routing simple requests to a cheaper model, the exact model-size-to-task question Morra writes about. Project 990 LLM-as-judge layer is also relevant to "when to trust model outputs".

## People
- Jon Morra, Chief AI Officer · LinkedIn: https://www.linkedin.com/in/jmorra/ · source: https://zefr.com/leadership (author of the hook column) (email: not looked up)
- Ryan Barker, Chief Technology Officer · LinkedIn: https://www.linkedin.com/in/rbarker1/ · source: https://zefr.com/leadership (email: not looked up)
- Or Levi, VP, Data Science · LinkedIn: https://www.linkedin.com/in/orlevi/ · source: https://zefr.com/leadership (email: not looked up)
- Notes: Email goes to Jon Morra rather than the CTO because he wrote the hook and runs AI. Co-CEOs/co-founders are Rich Raddon and Zach James. Also on the leadership page: Michael Villalobos (VP, Engineering), Wesley Tanner (VP, Data Engineering & Architecture). One listing (trysignalbase.com) says Vobile acquired Zefr on Oct 28, 2025; not confirmed elsewhere, Zefr still issues its own releases.

## Email draft
To: Jon Morra
Subject: AI Engineer reaching out about Zefr's AI classification team

Hi Jon,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Zefr's AI classification team. In your August AdExchanger column you argued that teams should match model size to the task, and that a brand safety call like "is this video suitable for a family-friendly campaign?" rarely needs the most expensive model.

At Methix I built an Azure OpenAI assistant for music artists, and I cut its costs about 20% by routing simple requests to a cheaper model while harder ones went to the larger one. I'd like to work on that same tradeoff at the scale of Zefr's classification.

Would you be open to a 15-minute chat?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Jon Morra (242 chars): Hi Jon, your AdExchanger column on matching model size to the task hit home. At Methix I cut Azure OpenAI costs about 20% by routing simple requests to a cheaper model. I'd like to work on Zefr's classification team. Open to a 15-minute chat?
- Ryan Barker (261 chars): Hi Ryan, I'm an AI Engineer at Project 990 running open-source LLMs with an LLM-as-judge check on every output. Zefr's work classifying content across TikTok, CapCut and YouTube is close to that. Would you be open to 15 minutes, or point me to the right person?
- Or Levi (261 chars): Hi Or, I'm an AI Engineer at Project 990 building LLM pipelines with an LLM-as-judge eval layer. Jon Morra's column on cost-of-pass for brand safety models is the kind of work I want to do. If I'd fit, would you point me to the right hiring manager or refer me?

## Log
- 2026-12-02 researched
