# Niantic Spatial
- Site: nianticspatial.com · San Francisco, CA (open roles in SF and London) · size ~182 (Built In) · 9 tech H-1B filings
- What they do: A 3D map of the real world (their Large Geospatial Model) with capture, reconstruction and visual positioning tools that let robots and devices know exactly where they are.
- Hook: "Putting Physical AI in its Place" (Nov 12, 2026, by Alan Paul, Computer Vision Researcher): explains how Niantic Spatial's Visual Positioning System takes camera images plus a coarse GPS fix and returns candidate positions and headings with calibrated uncertainties, so delivery robots know how much to trust an estimate when visual evidence is weak; uncertainty was checked against actual localization errors in work with urban delivery robot developers. Also recent: Object Interaction beta for splat scenes (Nov 10, 2026, Embodied AI Team).
- Hook source: https://www.nianticspatial.com/blog/physical-ai-in-its-place (also https://www.nianticspatial.com/blog/introducing-object-interaction)
- Vedant's angle: Project 990 LLM-as-judge layer that decides which generated outputs to trust, checked against data: same question as calibrated uncertainty, knowing when a model's answer is reliable.

## People
- Brian "Bam" McClendon, Chief Technology Officer (leads engineering of the Large Geospatial Model; co-founded Keyhole, which became Google Earth) · LinkedIn: not found · source: https://www.nianticspatial.com/en/about (email: not looked up)
- Alan Paul, Computer Vision Researcher · LinkedIn: not found · source: https://www.nianticspatial.com/blog/physical-ai-in-its-place (email: not looked up)
- Notes: CEO is Inhi Cho Suh (since Mar 2026); John Hanke is founder and executive chairman; Dave Citron joined as CPO (Sep 24, 2026). Company is the spinout that kept Niantic's mapping tech after the games were sold to Scopely (2025); had layoffs after the sale. Fit for Vedant's LLM work is weaker; this is mostly computer vision and 3D.

## Email draft
To: Brian McClendon
Subject: AI Engineer reaching out about Niantic Spatial's VPS work

Hi Brian,

I'm an AI Engineer at Project 990, and I'm reaching out because I'd like to work on Niantic Spatial's Visual Positioning System. In November Alan Paul's post described how VPS takes camera images and a rough GPS fix and returns positions with calibrated uncertainty, so a delivery robot knows how far to trust each estimate.

At Project 990 I run open-source models on a GPU cluster to write mission statements for 175,000+ nonprofits, and an LLM-as-judge layer decides which outputs to trust. Knowing when a model is wrong is the part I care most about.

Would you be open to a 15-minute chat, or point me to the right person?

I'm on STEM OPT, so no visa sponsorship is needed for up to three years.

Vedant Hirekar · vedanthirekar.com

## LinkedIn notes
- Brian McClendon (249 chars): Hi Brian, Alan Paul's November post on VPS returning positions with calibrated uncertainty for delivery robots caught my eye. I'm an AI Engineer at Project 990 with an LLM-as-judge layer that decides which outputs to trust. Open to a 15-minute chat?
- Alan Paul (280 chars): Hi Alan, your post on calibrated uncertainty in VPS for delivery robots was a great read. I'm an AI Engineer at Project 990 building LLM pipelines with an evaluation layer that decides which outputs to trust. If I'd fit, would you point me to the right hiring manager or refer me?

## Log
- 2026-12-02 researched
