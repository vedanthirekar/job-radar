# webAI
- Site: webai.com · Austin, TX · size ~49 (Built In) · 18 tech H-1B filings
- What they do: A platform and app for running teams of small, specialized AI models locally on a company's own devices instead of the cloud.
- Hook: Released TwiL-LM (Aug 2026; blog dated Aug 7, release dated Aug 10; credited to "the webAI Team"), a family of 1.7B and 3B formal-logic models that translate plain English into formal logic and check whether conclusions follow from premises. TwiL-LM3 (3B) beat gpt-oss-120b on rule induction (96.4 vs 65.2) and semantic parsing (87.6 vs 43.3) and answered about 2.6x faster; the 1.7B build is 1.06 GB quantized. Weights on Hugging Face (webAI-Official). David Stout (CEO): "What's surprised me most about TwiL is how useful it is beyond any single benchmark."
- Hook source: https://www.webai.com/blog/webai-releases-twil-lm-a-family-of-formal-logic-models-that-outreason-a-120b-model-and-run-on-an-iphone (also https://www.marktechpost.com/2026/08/10/webai-releases-twil-lm-a-1-7b-and-3b-formal-logic-model-family-for-autoformalization-on-local-hardware/)
- Vedant's angle: Project 990 pipeline running small open-source models (Mistral, Gemma) on a GPU cluster with an LLM-as-judge layer that checks each output: TwiL is a small model built to check reasoning.

## People
- Ethan Baird, Co-founder & Chief Research Officer · LinkedIn: not found · source: https://webai.com/company (email: not looked up)
- David Stout, Founder & CEO · LinkedIn: https://www.linkedin.com/in/davidpstout · source: https://webai.com/company and https://siliconvalleyinvestclub.com/companies/webai/team/david-stout/ (email: not looked up)
- Hossein Moghimifam, VP of Engineering · LinkedIn: not found · source: https://webai.com/company (email: not looked up)
- Notes: No CTO listed; Ethan Baird is the technical co-founder on the research side. Tyler Mauer is co-founder and CPO; Dr. Paul J. Maykish is Chief Intelligence Officer (runs webAI Intelligence Lab). Size from https://builtin.com/company/webai/teams. Newer blog posts (Nov 2026, about the webAI App: personas, groups, delegation) are listed at https://webai.com/blog but could not be fetched (permission timeout). Not to be confused with Opera's "WebAI" browser standard (Oct 2026).

## Email draft
To: Ethan Baird
Subject: AI Engineer reaching out about webAI's TwiL-LM research

Hi Ethan,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on webAI's small-model research. In August webAI released TwiL-LM, 1.7B and 3B models that turn plain English into formal logic and check whether conclusions follow, and the 3B model beat gpt-oss-120b on rule induction on local hardware.

At Project 990 I run open-source models (Mistral, Gemma) on a GPU cluster to write mission statements for 175,000+ nonprofits from IRS filings, and an LLM-as-judge layer checks each one. I'd like to help make that checking small enough to run locally.

Would you be open to a 15-minute chat?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Ethan Baird (259 chars): Hi Ethan, TwiL-LM caught my eye: a 3B model checking formal logic better than gpt-oss-120b, on local hardware. I run Mistral and Gemma on a GPU cluster at Project 990 with an LLM-as-judge layer checking outputs. Would love 15 minutes on webAI's research team.
- David Stout (252 chars): Hi David, your line that TwiL is useful beyond any single benchmark stuck with me. I run small open-source models at Project 990 with an LLM-as-judge layer checking each output. Would you be open to 15 minutes, or point me to the right person at webAI?
- Hossein Moghimifam (269 chars): Hi Hossein, I'm an AI Engineer at Project 990 running open-source models on a GPU cluster with an LLM-as-judge eval layer. webAI's local, small-model approach (TwiL-LM especially) is close to that. If I'd fit, would you point me to the right hiring manager or refer me?

## Log
- 2026-11-30 researched
