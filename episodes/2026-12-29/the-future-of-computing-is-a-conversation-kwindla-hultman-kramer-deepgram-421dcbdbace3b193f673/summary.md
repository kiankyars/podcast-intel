# The Future of Computing Is a Conversation — Kwindla Hultman Kramer, Deepgram

- Podcast: Latent Space
- Published: 2026-12-29
- Source: https://latent.space/p/dailygram
- Relevance: 4/5

Kwindla Hultman Kramer explains why production voice agents still favor modular speech and language-model pipelines, how latency changes model selection and local scheduling, and how Pipecat plans to stay vendor neutral under Deepgram. The conversation appears to have been recorded around Daily's October 2026 acquisition announcement even though this episode was published in December; time-sensitive statements should be read in that context.

**Why it matters:** Voice exposes system constraints that text-agent benchmarks hide: latency at the tail, interruptions, continuous context updates, and the need to prioritize audio output over other inference. Deepgram's acquisition also tests whether a commercial voice platform can maintain a credible open framework for competitors.

## Signals

- **Kramer says engineered speech-to-text, language-model, and speech-generation pipelines currently outperform end-to-end speech-to-speech models on production voice-agent requirements.** [00:27:45] _agents_developer_tools; observation; medium confidence._ He cites instruction following, tool calls, latency, cost, observability, and flexibility, while explicitly expecting speech-to-speech models to improve; his comparative benchmarks are internal and not disclosed here.
- **Kramer says Pipecat teams increasingly use post-trained open-weight models for voice because newer reasoning-focused frontier models are often too slow for interactive calls.** [00:26:37] _frontier_labs_models; observation; medium confidence._ He names Nemotron 3 and Gemma as models being adapted for production voice and distinguishes fast response from general reasoning benchmark performance; he does not quantify deployment share.
- **Kramer targets a 95th-percentile time to first answer token below 1.5 seconds for a voice concierge, and says high-accuracy models often miss that threshold.** [00:31:56] _agents_developer_tools; observation; medium confidence._ He describes a roughly 30-turn, tool-using conference concierge benchmark and says model rankings change when sorted by latency; he notes first audio arrives later than the first text token.
- **Kramer argues that voice agents need nonblocking context compaction and a shared real-time context layer across multiple model loops.** [00:46:12] _agents_developer_tools; observation; medium confidence._ He says Pipecat already runs asynchronous compaction during a live conversation and describes an open Real-Time Context Standard for passing context among differently shaped models.
- **Kramer says local voice agents can improve perceived response time by scheduling memory bandwidth and GPU work around the first sentence of speech, with voice generation sometimes moved to CPU.** [01:05:03] _semiconductors_compute; observation; medium confidence._ In his local demo he prioritizes prefill for the first spoken sentence, runs a speech model on CPU to free GPU bandwidth, and treats later text tokens as less urgent because speech consumes them slowly.
- **Kramer says Pipecat is moving to an independent foundation with a steering committee that includes Deepgram competitors as Deepgram acquires Daily.** [01:13:18] _companies_capital_allocation; observation; high confidence._ He describes transparent merge rules, community governance, and standards work; Daily and Deepgram announced the acquisition and foundation in October, so this is not a newly announced December deal.

## Changed Views Or Tensions

- Voice model selection can reverse when tail latency and first audio output are considered alongside answer accuracy.
- Modular multi-model voice architectures retain practical advantages over current end-to-end speech models, according to a production framework builder.

## Follow-Ups

- Check Pipecat Foundation governance, committee membership, and vendor-neutral contributions after Deepgram's acquisition of Daily.
- Compare voice systems on task success and audio response latency at the 95th percentile under the same serving setup.
- Track whether end-to-end speech models close the production gaps Kramer names, using published system-level evaluations.
