# LangChain
- Site: langchain.com · San Francisco, CA · size ~435 (Sacra, Nov 2026) · 26 tech H-1B filings
- What they do: Open-source agent frameworks (LangChain, LangGraph, Deep Agents) plus LangSmith, a platform for tracing, evaluating, deploying, and now fine-tuning LLM agents.
- Hook: LangSmith Fine-Tuning launched in public beta (Sep 24, 2026, post by Ankush Gola, Jake Broekhuizen, and Vivek Trivedy). It adds `smithtune`, a CLI that turns LangSmith agent trajectories into a training set, fine-tunes through Fireworks or Baseten (SFT only for now), and uploads eval results to LangSmith against the base model. A fine-tuned Kimi K3 scored 96.0 vs 90.0 base on a subset of their IssueBench. Repeated in the Oct 15, 2026 newsletter (announced at Interrupt NYC and London). Related: June 15, 2026 LangChain Labs + Fireworks post on a LoRA-tuned Qwen-3.5-35B "trace judge" that is up to 100x cheaper to serve.
- Hook source: https://www.langchain.com/blog/langsmith-fine-tuning (also https://langchain.com/blog/october-2026-langchain-newsletter, https://langchain.com/blog/building-a-100x-cheaper-trace-judge-with-fireworks)
- Vedant's angle: Project 990 pipeline running open-source models (Mistral, Gemma) on a GPU cluster with an LLM-as-judge layer scoring every output: exactly the judged-trajectory data that smithtune turns into training sets. Also uses LangGraph and LangSmith tracing in his ticket resolution project.

## People
- Ankush Gola, Co-founder & CTO · LinkedIn: https://www.linkedin.com/in/ankush-gola-77255866 · source: https://siliconvalleyinvestclub.com/companies/langchain/team/ankush-gola/ and https://www.langchain.com/blog/langsmith-fine-tuning (email: ankush@langchain.dev)
- Vivek Trivedy, Head of Applied Research (LangChain Labs) · LinkedIn: https://www.linkedin.com/in/vivek-trivedy-433509134 · source: https://www.ai.engineer/speakers/vivek-trivedy (email: not looked up)
- Notes: Harrison Chase is co-founder and CEO. Jake Broekhuizen (technical lead, per https://www.traeai.com/entities/jake-broekhuizen) co-wrote the fine-tuning post; LinkedIn not found. Size from https://sacra.com/c/langchain. The www.langchain.com/blog index could not be fetched (permission timeout), so posts after mid-October were not checked.

## Email draft
To: Ankush Gola <ankush@langchain.dev>
Subject: AI Engineer reaching out about LangSmith Fine-Tuning

Hi Ankush,
I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on LangSmith Fine-Tuning. In September you, Jake Broekhuizen and Vivek Trivedy launched it with smithtune, a CLI that turns LangSmith agent trajectories into fine-tuned models through Fireworks or Baseten, then compares them with the base model.

At Project 990 I run open-source models (Mistral, Gemma) on a GPU cluster to write mission statements for 175,000+ nonprofits from IRS filings, and an LLM-as-judge layer scores every output. Turning judged outputs into training data is the part I'd most like to learn.

Would you be open to a 15-minute chat, or could you point me to the right person?

(Gmail signature added automatically.)

## LinkedIn notes
- Ankush Gola (267 chars): Hi Ankush, I read the September post on LangSmith Fine-Tuning and smithtune. I run Mistral and Gemma on a GPU cluster at Project 990 with an LLM-as-judge layer scoring every output, which is the data smithtune trains on. Would love 15 minutes on the fine-tuning team.
- Vivek Trivedy (265 chars): Hi Vivek, your fine-tuning work with smithtune and the Fireworks trace judge is close to what I do at Project 990: open-source models on a GPU cluster with an LLM-as-judge layer. If I'd fit LangChain Labs, would you point me to the right hiring manager or refer me?

## Log
- 2026-11-30 researched
- 2026-12-09 email found in Apollo for Ankush Gola (ankush@langchain.dev); draft updated to current rules; scheduled in Gmail for 2026-12-10 1:23 pm ET
- 2026-12-15 follow-up 1 sent to Ankush Gola
- 2026-12-22 follow-up 2 sent to Ankush Gola
