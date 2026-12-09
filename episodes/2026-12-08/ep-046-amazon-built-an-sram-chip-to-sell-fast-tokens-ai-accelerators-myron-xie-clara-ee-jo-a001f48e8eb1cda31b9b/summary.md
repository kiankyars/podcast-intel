# Ep. 046 - Amazon Built an SRAM Chip to Sell Fast Tokens (AI Accelerators) | Myron Xie, Clara Ee, Jordan Nanos

- Podcast: SemiAnalysis Weekly
- Published: 2026-12-08
- Source: https://podcasters.spotify.com/pod/show/jordan-nanos/episodes/Ep--046---Amazon-Built-an-SRAM-Chip-to-Sell-Fast-Tokens-AI-Accelerators--Myron-Xie--Clara-Ee--Jordan-Nanos-e3tqvsk
- Relevance: 4/5

SemiAnalysis interprets AWS's SRAM-heavy Trainium3 SR and Trainium4 announcements, including memory and network design for low-latency inference and large scale-up domains. Dates, lane counts, and cost figures are analyst estimates, as the episode itself warns.

**Why it matters:** The proposed architecture signals AWS's interest in selling fast token generation alongside conventional accelerator capacity. The detailed projections should be checked against product specifications and deployments.

## Signals

- **SemiAnalysis says Trainium3 SR combines roughly 4 GB of on-package SRAM with a Trainium-based system for low-latency token generation.** [01:49] _semiconductors_compute; observation; medium confidence._ The analysts describe a chip and rack design intended to hold decode working data in SRAM, while warning that some design details are estimates.
- **The analysts say AWS is designing Trainium4 scale-up configurations reaching 1,152 chips.** [23:13] _semiconductors_compute; forecast; medium confidence._ They discuss NeuronLink topology, switch lanes, and optical networking as estimated routes to larger connected accelerator domains.
- **The panel expects demand for premium fast-token inference but says the size and pricing of that market remain uncertain.** [16:26] _applications_business_models; inference; medium confidence._ They distinguish ordinary and ultra-fast token rates and debate which applications will pay for lower latency.

## Changed Views Or Tensions

- AWS appears to be targeting a distinct premium fast-token segment with SRAM-heavy inference hardware.

## Follow-Ups

- Compare SemiAnalysis's estimates with AWS product specifications and measured serving benchmarks.
- Track availability and pricing of Trainium3 SR and Trainium4 capacity.
