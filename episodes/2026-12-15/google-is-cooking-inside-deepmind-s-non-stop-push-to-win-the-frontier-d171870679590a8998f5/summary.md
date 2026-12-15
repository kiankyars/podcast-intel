# Google is cooking: Inside DeepMind’s non-stop push to win the frontier

- Podcast: Lenny's Podcast
- Published: 2026-12-15
- Source: https://www.lennysnewsletter.com/p/google-is-cooking
- Relevance: 5/5

Google DeepMind post-training lead Melvin Johnson described the team's faster release cycle, specific behavior targets for Gemini Neon, the supervised and reinforcement-learning pipeline, design training, and model-assisted research. These are first-party explanations, while the reported hallucination rate lacks a published evaluation definition.

**Why it matters:** The interview shows Google deliberately trading marginal benchmark capability for model behavior and speed, and identifies where feedback loops and product integration matter to frontier competition.

## Signals

- **Johnson says DeepMind restored rapid post-training iterations after a slower Gemini release cadence proved ineffective; the team prepared evaluations and a post-training recipe while a larger pre-training run completed.** [03:00] _frontier_labs_models; observation; high confidence._ He connected the 3.6-3.8 practice sequence and Argon-to-Neon releases to an intentional change in operating speed, rather than a single leadership change.
- **Johnson says Neon targeted Carbon-level frontier intelligence at faster response speed, while the team sometimes chose better behavior over roughly 2% higher task performance.** [08:00] _frontier_labs_models; observation; high confidence._ He said behavior metrics outnumbered capability metrics on an internal leaderboard and described explicit trade-offs made for user experience.
- **Johnson says an internal hallucination measure fell from a double-digit percentage on Argon to low single digits on Neon, though he did not define the benchmark or denominator.** [12:00] _frontier_labs_models; observation; medium confidence._ He linked over-helpful volunteering of unsupported details to hallucinations and said external user reports exposed behavior internal tests missed.
- **Johnson describes Gemini post-training as supervised fine-tuning followed by reinforcement learning with rewards that can gate correctness, readability, scope control and hallucination.** [21:00] _frontier_labs_models; observation; high confidence._ He described sampling multiple rollouts from the supervised checkpoint and evaluating them against a composite reward design; he said a post-training run can take weeks depending on model size and goals.
- **Johnson says DeepMind is using Google designers' iterative corrections, not just finished artifacts, to improve Gemini's website and presentation design.** [30:00] _agents_developer_tools; observation; high confidence._ He described designers pushing a capable model through many revisions and the team learning from both the final result and the sequence of rejected outputs.
- **Johnson judges the current gap between frontier closed-weight and open-weight models to be unusually large, while saying Google remains committed to Gemma and expects further open-weight catch-up.** [41:30] _frontier_labs_models; opinion; medium confidence._ He contrasted midyear open-model progress with the current frontier and did not claim a measured gap size or predict when it would close.
- **Johnson says Google already uses models to help plan evaluations, data and post-training experiments, including parallel agent exploration, but describes this as expert-guided research acceleration.** [49:15] _frontier_labs_models; observation; high confidence._ He framed current recursive improvement as humans working with model-generated options rather than models autonomously running the full research loop.

## Changed Views Or Tensions

- Gemini Neon was shaped by an explicit choice to prioritize behavioral quality and speed over some benchmark gain.
- Google's model-assisted research is already operational but remains expert-guided.

## Follow-Ups

- Ask DeepMind for the hallucination evaluation definition and comparable per-model results.
- Track whether expert design feedback appears in later Gemini releases.
- Compare Neon performance and latency on independent tasks with Carbon and competing models.
