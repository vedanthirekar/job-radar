# Dyna Robotics
- Site: dynarobotics.ai · Redwood City, CA · size ~188 (Revelio Labs, June 2026: https://www.reveliolabs.com/companies/dyna-robotics/employees) · 11 tech H-1B filings
- What they do: Builds general-purpose commercial robots run by its own robot foundation models (DYNA-2 world-action model) for jobs like laundry, food prep, and data-center tasks.
- Hook: On Sep 30, 2026 Dyna released Dyna 2.1, a wheeled two-arm semi-humanoid meant to run a full work shift (e.g., loading washers, folding and shelving towels), with a vision-language orchestrator for multi-step workflow reasoning, a whole-body controller, error recovery without human help, and the team optimizing for mean time between interventions (MTBI). Co-founder and CEO Lindon Gao: "Our goal is to make general purpose robots commercially viable for real-world scenarios." Earlier (Aug 24, 2026) Dyna unveiled DYNA-2, trained on 1M+ hours of human egocentric video; co-founder Jason Ma: "Action data is scarce, but video is everywhere."
- Hook source: https://theaiinsider.tech/2026/09/30/dyna-robotics-launches-new-robot-for-full-shift-work/ (DYNA-2: https://www.robotics247.com/article/dyna-robotics-unveils-dyna-2-world-action-model)
- Vedant's angle: Multi-agent ticket resolution system (LangGraph, FastAPI) that plans multi-step work, pauses for human approval, and is scored on a 60-case golden test set: a software-side parallel to the orchestrator plus intervention tracking. Honest gap: no robotics experience.

## People
- York Yang, Co-founder & CTO (previously co-founder and CTO of Caper AI, acquired by Instacart) · LinkedIn: https://www.linkedin.com/in/ysyyork · source: https://siliconvalleyinvestclub.com/companies/dynarobotics/team/york-yang/ (email: not looked up)
- Jason Ma, Co-founder & Chief Scientist (former Google DeepMind researcher) · LinkedIn: https://www.linkedin.com/in/jason-ma-742224a2 · source: https://siliconvalleyinvestclub.com/companies/dynarobotics/team/jason-ma/ and https://www.robotics247.com/article/dyna-robotics-unveils-dyna-2-world-action-model (email: not looked up)
- Notes: Lindon Gao is co-founder and CEO (company is over 50 people). Dyna is hiring a Head of Engineering and a Staff Full Stack Engineer (builtin.com). LinkedIn URLs come from the Silicon Valley Investclub profile pages, not LinkedIn itself.

## Email draft
To: York Yang
Subject: AI Engineer reaching out about Dyna's robot software stack

Hi York,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Dyna's robot software stack. In September you released Dyna 2.1, a two-arm robot built to run a full laundry shift, with a vision-language orchestrator planning the steps and the team tracking mean time between interventions.

I've built a smaller software version of that loop: a multi-agent ticket resolution system in LangGraph and FastAPI that plans multi-step work, pauses for human approval on sensitive actions, and is checked against a 60-case golden test set.

Would you be open to a 15-minute chat?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- York Yang (270 chars): Hi York, Dyna 2.1 running a full laundry shift and tracking time between interventions caught my eye. I built a LangGraph multi-agent system that plans multi-step work with human approval on sensitive steps. I'd like to work on Dyna's software stack. Open to 15 minutes?
- Jason Ma (262 chars): Hi Jason, your point that action data is scarce but video is everywhere stuck with me after the DYNA-2 launch. I'm an AI Engineer at Project 990 building LLM pipelines and agents. If I could fit on Dyna's team, would you point me to the right person or refer me?

## Log
- 2026-11-30 researched
