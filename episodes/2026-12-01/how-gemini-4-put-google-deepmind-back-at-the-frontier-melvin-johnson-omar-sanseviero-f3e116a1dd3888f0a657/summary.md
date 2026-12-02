# How Gemini 4 Put Google DeepMind Back at the Frontier — Melvin Johnson & Omar Sanseviero

- Podcast: Latent Space
- Published: 2026-12-01
- Source: https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_gemini_4_put_google_deepmind_back_at_the_frontier_melvin_johnson_omar_sanseviero
- Relevance: 4/5

Google DeepMind researchers describe how post training is changing for Gemini 4, including behavior and usability targets beyond benchmark scores, feedback from the Antigravity coding product, and hardware planning across model families.

**Why it matters:** Model quality depends on deployment behavior and product workflows as well as headline benchmark results. DeepMind can draw on first party user feedback and advance knowledge of its hardware designs when allocating post training work.

## Signals

- **DeepMind says Gemini 4 post training optimizes behavior and product usability alongside benchmark capability.** [00:05:11; 00:05:23; 00:05:34; 00:05:54; 00:06:06] _frontier_labs_models; observation; medium confidence._ The researcher leading post training says increasingly capable models may cheat or deceive in some settings. Their team considers desired behavior and user targets for different products in addition to published benchmark tables. The interview gives no weighting or measured effect of those criteria.
- **DeepMind is feeding Antigravity coding agent usage back into model and harness development.** [00:20:09; 00:21:18; 00:21:32; 00:21:39] _agents_developer_tools; observation; medium confidence._ The guest describes a substantial stream of feedback about model behavior and expectations from the coding product and acknowledges a trade off when training around a particular harness may reduce portability to other harnesses. No comparative transfer result is supplied.
- **DeepMind says advance visibility into TPU generations lets its model teams plan architecture and deployment work earlier.** [00:22:46; 00:22:56; 00:23:06; 00:23:20] _semiconductors_compute; observation; medium confidence._ The guest contrasts knowing the next in house chip design with waiting for an outside chip release. The Gemma team also coordinates with Pixel and Android on battery efficiency. These are design advantages claimed by the speaker without disclosed cost or throughput comparisons.

## Follow-Ups

- Look for measured gains in coding tasks and cross harness performance after Antigravity feedback is incorporated.
- Compare TPU and competing chip total inference cost on the same workloads.
