# How Harbor Became the Standard for AI Agent Evals — Alex Shaw, Manifest

- Podcast: Latent Space
- Published: 2026-12-15
- Source: https://latent.space/p/harbor
- Relevance: 5/5

Alex Shaw describes the launch of Manifest, a company offering hosted infrastructure around the open-source Harbor framework for agent evaluations and reinforcement-learning environments. He details Harbor Hub's task management, rollout execution, inspection and comparison workflow; the quality-control bottleneck in creating trustworthy tasks; and large, unaudited usage estimates from anonymous open-source telemetry. The host gives a different token figure in his introduction, so Shaw's later figure is attributed specifically to him.

**Why it matters:** Agent evaluation is moving from occasional benchmark runs toward infrastructure used for model training, agent development and company-specific optimization. Harbor's claimed scale and the launch of a hosted product suggest an emerging commercial layer, while verifier quality and the reliability of telemetry remain key questions.

## Signals

- **Shaw says anonymous Harbor telemetry indicates about 500 trillion tokens and $400 million of token spend pass through the open-source framework each week.** [00:54:14] _agents_developer_tools; observation; low confidence._ He gives both figures near the end of the interview and says the token volume is about twice OpenRouter's, while stressing that Harbor is open source rather than a hosted gateway. The host earlier says 600 trillion tokens; neither number is independently audited here.
- **Shaw says the Harbor team is launching Manifest as a company and Harbor Hub as its hosted, API-first product for agent evaluation workflows.** [00:33:54] _companies_capital_allocation; observation; high confidence._ He identifies Manifest as the new company around Harbor and describes Harbor Hub's publish, run, inspect, compare and rank workflow, including versioned public or private tasks, cached results and auditable runs. He says Terminal Bench already runs on Harbor Hub and uses it as the leaderboard system of record.
- **Shaw says the main bottleneck is now building reliable reinforcement-learning environments and verifiers, especially as agents generate more of the tasks themselves.** [00:39:00] _agents_developer_tools; observation; high confidence._ He says users struggle to judge task quality and that synthetic task creation still needs human judgment about instructions, environment assumptions and reward hacking. He identifies verifier QA and trajectory failure analysis as planned Harbor Hub work.
- **Shaw says Terminal Bench tasks undergo model rollouts, deliberate cheating probes, independent checks and domain-expert review before acceptance.** [00:21:08] _agents_developer_tools; observation; high confidence._ He recalls Nicholas Carlini finding bugs in early tasks and describes agents asked to exploit a task, other agents checking those trajectories, multiple human reviewers and public pull-request discussions. He notes even cheating probes can falsely claim success.
- **Shaw says Harbor Hub already has millions of uploaded tasks, and agents account for the majority of its usage.** [00:36:33] _agents_developer_tools; observation; medium confidence._ He describes company-wide sharing of versioned tasks, says millions have been uploaded, and later says the API and CLI receive most usage from agents running experiments. No active-user, revenue or paid-customer count is given.
- **Shaw says cloud sandbox support expanded Harbor from roughly eight to ten local rollouts to hundreds of concurrent cloud rollouts, with milestone checks and simulated users for longer tasks.** [00:07:57] _agents_developer_tools; observation; medium confidence._ He describes offloading environments to cloud sandboxes, checking intermediate milestones before a long task finishes and using a simulated user to interact with an agent over a multi-turn rollout. He says many sandbox providers still impose a 24-hour limit.
- **Shaw expects company-specific private evaluations to matter more than public benchmarks for choosing and improving models.** [00:12:48] _companies_capital_allocation; forecast; medium confidence._ He says public benchmarks have served comparison and marketing, while companies increasingly build internal evaluations of their own work. He also says public benchmarks remain useful as third-party checks, but high-quality new tasks are constrained by expert authors and robust verifiers.

## Changed Views Or Tensions

- Harbor's creator claims usage at a scale that could support a significant hosted evaluation business, but the telemetry estimate requires independent validation.
- Reliable verifier construction and task quality control may constrain agent evaluation more than rollout execution alone.

## Follow-Ups

- Verify Harbor's token and spend estimates and resolve the 500 trillion versus 600 trillion discrepancy in the interview.
- Track Harbor Hub paid adoption and pricing separately from open-source task uploads.
- Assess how Harbor Hub tests synthetic tasks for reward hacking and domain correctness.
