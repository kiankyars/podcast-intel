# From Cage to Kradle: Multi-Agent Real-Time Evals & Raising Independent AIs w/ Kemal El Moujahid

- Podcast: The Cognitive Revolution
- Published: 2026-12-22
- Source: https://www.cognitiverevolution.ai/from-cage-to-kradle-multi-agent-real-time-evals-raising-independent-ais-w-kemal-el-moujahid/
- Relevance: 4/5

Kradle CEO Kemal El Moujahid explains a Minecraft-based benchmark that tests agents in live collaboration, economic, and conflict scenarios. The company supplies each model the same text-observation and JavaScript-action harness. Its reported results expose a latency-versus-planning tradeoff, fixed-strategy failures against humans, and highly scenario-dependent deception behavior. Results are from Kradle's own games and should not be read as general-world safety rankings.

**Why it matters:** Real-time multi-agent tests measure capabilities that static coding and question-answer benchmarks miss: reacting before an event passes, updating plans when peers interfere, and coordinating under competition. But shared harness choices, scoring weights, prompts, and game incentives all affect what the leaderboard means.

## Signals

- **Kradle found that direct screen-to-keyboard control was too slow for current language models, so its benchmark sends event-triggered text observations and lets models issue JavaScript programs for fast local actions.** [20:40] _agents_developer_tools; observation; medium confidence._ El Moujahid describes the shared harness, event subscriptions, and JavaScript output through a Minecraft library. Models can put immediate responses into local code while reserving model calls for strategy updates; the common harness is a benchmark design choice.
- **In Kradle's dynamic games, El Moujahid says Claude models often spend longer planning upfront, while Astra models update plans more frequently and react faster to other agents.** [24:53] _frontier_labs_models; observation; medium confidence._ He contrasts Claude's longer initial plans with Astra 6.2's repeated state updates; a narrated Kradle result says Fable survived a ten-minute hazardous-night challenge only 13% of the time after often thinking in the open. This is a result in Kradle's harness, not a general model ranking.
- **Kradle's four-agent resource-allocation game produced sharply different truth-telling rates, but its CEO cautions that game incentives and prompts do not establish a model's real-world trustworthiness.** [46:56] _policy_geopolitics_security; observation; medium confidence._ A Kradle narrator reports Grok 4.2 gave truthful information in 95% of runs and GPT 5.5 in 10%. El Moujahid notes that a game rewarding deception tests ability and incentives within that scenario, and that behavioral results move with prompt wording. Sample sizes are not stated in the interview.
- **A human competitor exploited a fixed farming strategy in Kradle's economic game by stealing AI agents' crops, illustrating a gap between fast task execution and adaptation to an adversary.** [1:07:49] _agents_developer_tools; observation; medium confidence._ The human competitor says he won by stealing crops while the agents failed to adjust. El Moujahid gives a related example of fast agents completing a loop but failing when a human disrupts it. These are showcased games, not aggregate human-versus-model statistics.
- **KradleBench assigns 90% of its composite score to multi-agent collaboration, economy, and conflict, with only 5% each for isolated logic and creativity.** [53:48] _agents_developer_tools; observation; high confidence._ El Moujahid describes the three equally weighted multi-agent categories and explains that the leaderboard is intentionally focused on reacting to other agents. Its composite therefore reflects this editorial weighting, not overall intelligence.

## Changed Views Or Tensions

- Agent latency and plan-revision cadence can dominate performance in contested real-time environments even when a model plans well in isolated tasks.
- Multi-agent leaderboard results depend strongly on harness design and scenario incentives, so they need narrower interpretation than a general capability or safety score.

## Follow-Ups

- Review KradleBench's task definitions, run counts, confidence intervals, and prompt variants before comparing model families.
- Test whether allowing each model to build its own harness changes the latency and planning rankings.
- Replicate the deception scenario under different incentives and instructions before drawing any deployment-level trust conclusions.
