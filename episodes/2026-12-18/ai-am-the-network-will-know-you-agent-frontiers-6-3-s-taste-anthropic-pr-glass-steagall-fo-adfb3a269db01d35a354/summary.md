# AI:AM: The Network Will Know You: Agent Frontiers, 6.3's Taste, Anthropic PR, Glass–Steagall for AI?

- Podcast: The Cognitive Revolution
- Published: 2026-12-18
- Source: https://www.cognitiverevolution.ai/ai-am-the-network-will-know-you-agent-frontiers-6-3-s-taste-anthropic-pr-glass-steagall-for-ai/
- Relevance: 4/5

A weekly highlights compilation pairs operational accounts from Warp, Deepgram, and Orbital Industries with Daniel Miessler's agent-workflow advice. The most concrete disclosures are Warp's reported drop in coding-agent cost per pull request, its risk-rated merge gate, Deepgram's real-time latency constraint and voice-cloning policy, and the limited sampling in an Orbital protein-folding simulation. These are selected interview clips, not independent benchmarks or complete case studies.

**Why it matters:** The clips expose practical constraints behind agent adoption: unit costs and human intervention, code-change risk, latency for voice applications, and the gap between a plausible molecular simulation and statistically useful physical estimates. Company executives describe their own systems, so the numbers and performance claims warrant independent follow-up.

## Signals

- **Warp says the cost per pull request in its internal coding-agent factory fell from roughly $80 to $10; it also tracks PR throughput and human steers per PR.** [35:31] _agents_developer_tools; observation; medium confidence._ Warp CEO Zach Lloyd gives the two cost figures and names the other metrics. He calls cost per PR an imperfect measure and does not specify the accounting basis or quality-adjusted output.
- **Warp is adding a separate agent-based merge gate that grades code-change sensitivity, begins merging changes judged safe, and checks downstream effects; sensitive changes get additional review.** [33:54] _agents_developer_tools; observation; medium confidence._ Lloyd describes the gate and post-merge tracking at 33:54. At 33:03 he says production bugs and reverts should feed the risk rating and that potential security changes receive a separate security review.
- **Deepgram's CEO argues that voice agents requiring responses within about 100 milliseconds favor systems optimized for real time over simply scaling an end-to-end model.** [03:12] _applications_business_models; opinion; medium confidence._ Scott Stephenson cites a 100-millisecond response constraint for voice agents and self-driving systems. This is his architectural argument, not a comparative latency benchmark in the episode.
- **Orbital Industries says its molecular simulation can show protein-folding events, but a roughly 100-nanosecond run samples too few events to estimate properties such as folding temperature reliably.** [1:03:26] _frontier_labs_models; observation; medium confidence._ Tim Duignan says the run requires millions of calculations yet yields only a handful of folding events, while thousands would be needed for convergence. The clip provides no independent validation or full-size protein result.
- **Daniel Miessler says cross-model agent comparisons need each model's native tools and harness plus equivalent organizational context.** [24:26] _agents_developer_tools; opinion; medium confidence._ Miessler describes upgrading model-specific agents to use their documented harness capabilities and feeding them the same constitution and preferences files after finding missing context affected results. No controlled comparison is presented.
- **Deepgram says it has withheld voice cloning while waiting for stronger controls such as fingerprinting and watermarking.** [56:51] _policy_geopolitics_security; observation; medium confidence._ Stephenson states Deepgram has not allowed voice cloning to date and argues for technical detection and industry protocols. The clip does not establish whether those controls are now sufficient.

## Changed Views Or Tensions

- Coding-agent economics are becoming measurable at the workflow level, but cost per PR alone does not establish quality or net engineering productivity.
- Risk-rated automated merges appear to be moving from concept into limited internal deployment at Warp.

## Follow-Ups

- Ask Warp how its cost per PR is calculated and whether defect rates, reverts, and human review time changed as costs fell.
- Look for independent latency measurements of specialized voice systems against larger end-to-end models at equivalent quality.
- Check Orbital's published validation and the scale of proteins and folding-event samples before extrapolating the clip to biological utility.
