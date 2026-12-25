# AI:AM: GPT-Ada the Discovery Machine, Anthropic's Slide Into RSI & Rep. Liccardo Wants Pacing Ideas

- Podcast: The Cognitive Revolution
- Published: 2026-12-24
- Source: https://www.cognitiverevolution.ai/ai-am-gpt-ada-the-discovery-machine-anthropic-s-slide-into-rsi-rep-liccardo-wants-pacing-ideas/
- Relevance: 4/5

This AI:AM highlights episode combines the hosts' reading of OpenAI and Anthropic releases with interviews about formal verification, small-business software, and frontier-model governance. The strongest independently checkable items are OpenAI's restricted Voyager access to GPT-Ada, Axiom Math's scoped proof for an OpenSSL TLS client, and Anthropic's reported split between AI-led model-development and risk-mitigation work. Guest claims about broader AI discovery or regulation are mostly forecasts and opinions.

**Why it matters:** Selective access to emerging research models may shape who can use new capabilities first. Formal verification shows a concrete way AI-assisted proof work can inspect critical software, but its specified build and assumptions define the guarantee. Anthropic's own work-trace figures expose a possible automation gap between improving models and mitigating their risks, while also showing increased human risk-mitigation effort.

## Signals

- **The hosts report that OpenAI is offering GPT-Ada first through Voyager to selected companies and research organizations, rather than releasing it generally.** [04:57] _frontier_labs_models; observation; high confidence._ Prakash describes the restricted program at 04:57. OpenAI's own Voyager announcement confirms selected-partner access; claims about a still stronger internal model in the conversation are not established by this episode.
- **Axiom Math says it formally proved functional equivalence between a specified OpenSSL TLS 1.3 client build and a Lean specification, with a separate RSA-PSS security proof.** [18:17] _policy_geopolitics_security; observation; high confidence._ Axiom CEO Karina Hong describes compiling C to WebAssembly and proving equivalence in Lean. Axiom's technical report limits the result to a fixed configuration and supported API, and excludes side channels and some runtime cases; the proof is not a blanket guarantee for all OpenSSL deployments.
- **Anthropic reports that AI drove about 58% of model-development work versus 37% of technical risk-mitigation work in October, under human supervision at its AL4 level.** [1:17:57] _frontier_labs_models; observation; medium confidence._ Nathan cites the split at 1:17:57. Anthropic's work-trace report confirms it and says the difference largely narrows when comparing equally fuzzy tasks; human time on risk mitigation nearly tripled from January to October. The categories and estimates are approximate, not a direct safety-outcome measure.
- **Emergent CEO Mukund Jha says current publicly available models are approaching sufficiency for many of his small-business customers' custom software needs, while enterprise deployment still requires process and data cleanup.** [42:46] _applications_business_models; observation; medium confidence._ He says several internal app-building benchmarks have saturated and describes a parking-service owner who built custom software; for enterprises he emphasizes unclear processes, scattered data, and the continuing role of implementation staff. This is a vendor's qualitative account without cohort metrics.
- **The new Model Governance Observatory plans to test whether frontier models follow their published behavior rules and to examine who writes those rules and can grant exceptions.** [55:15] _policy_geopolitics_security; observation; medium confidence._ Co-chair Kevin Frazier describes constitutional stress tests and says the observatory has trusted relationships with some labs. He argues that public model specs can be aspirational, so compliance and internal decision workflows need scrutiny; no audit results are given here.

## Changed Views Or Tensions

- Access to OpenAI's most advanced research capabilities is becoming a selective partner channel with potential distribution consequences.
- Formal verification of a critical open-source component is now concrete, but proof scope matters as much as the headline.
- Anthropic's AI-led work share differs across model development and technical risk mitigation, with substantial growth in human risk-mitigation time as well.

## Follow-Ups

- Track Voyager eligibility, pricing, and which GPT-Ada capabilities later become generally available.
- Review Axiom's exact OpenSSL proof assumptions and OpenSSL's eventual treatment of the privately reported issues.
- Watch subsequent Anthropic work-trace reports for changes in the automation and staffing gap, using consistent task definitions.
- Seek independent evidence on Emergent customer retention and the share of apps that reach production without human implementation help.
