# Meter
- Site: meter.com · San Francisco, CA · size ~380 (Revelio Labs, June 2026: https://www.reveliolabs.com/companies/meter/employees) · 16 tech H-1B filings
- What they do: Network infrastructure as a service for businesses: Meter designs its own access points, switches, and firewalls, installs and runs the network, and adds software (Command, a natural-language interface) aimed at networks that run themselves.
- Hook: On Nov 2, 2026 Meter acquired Packet Pushers, the networking podcast, blog, newsletter, and Slack community, saying it will fund the content without sponsorships and keep it editorially independent (company blog post, no named author; CEO Anil Varanasi discusses it in a podcast episode). Paired with Meter's open "Software Engineer, Models" role (undated posting): the Models team is building a structured record of how network engineers diagnose incidents, starting with an annotation interface over historical support tickets (about 60 days) and model benchmarks from that pipeline (about 90 days), to train models that can manage customer networks autonomously.
- Hook source: https://www.meter.com/blog/meter-acquires-packet-pushers (Nov 2, 2026); role: https://startup.jobs/software-engineer-models-meter-com-7988855
- Vedant's angle: Multi-agent ticket resolution system (LangGraph, FastAPI) with a 60-case golden test set, plus the LLM-as-judge evaluation layer at Project 990. The Models role is about turning support tickets into labeled reasoning data and benchmarks, which is close to that eval work.

## People
- Sunil Varanasi, Co-founder & CTO · LinkedIn: not found · source: https://www.cbinsights.com/company/meter-1/people and https://fortune.com/2024/08/21/meter-cofounders-sunil-anil-varanasi-launch-command-product (email: not looked up)
- Notes: Anil Varanasi is Co-founder & CEO (https://www.meter.com/newsroom/meter-acquires-wiredscore); the Models posting says the CEO leads that product roadmap, so he is a fallback recipient. Nitan Shalon and Sameer Ismail authored Meter engineering/product posts on Command (2024 to 2025) but their titles were not confirmed. No engineer LinkedIn found. Meter also acquired WiredScore (Mar 25, 2026). Hook is weak on its own (a media acquisition); the Models role is the real reason to write.

## Email draft
To: Sunil Varanasi
Subject: AI Engineer reaching out about Meter's Models team

Hi Sunil,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Meter's Models team. Your open Software Engineer, Models posting describes an annotation tool over past support tickets, so models can learn how network engineers diagnose incidents, and then benchmarks built from that data.

I've built the evaluation side of this on a small scale: a multi-agent ticket resolution system in LangGraph, checked against a 60-case golden test set, with sensitive actions held for human approval.

Would you be open to a 15-minute chat, or could you point me to whoever hires for Models?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Sunil Varanasi (280 chars): Hi Sunil, I read the Models role at Meter: annotating old support tickets so models learn how network engineers diagnose incidents, then benchmarks. I built a LangGraph ticket resolution system with a 60-case golden test set. Would you be open to 15 minutes about the Models team?

## Log
- 2026-11-30 researched
