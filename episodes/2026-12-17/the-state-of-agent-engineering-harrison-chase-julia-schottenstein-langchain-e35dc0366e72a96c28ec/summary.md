# The State of Agent Engineering — Harrison Chase & Julia Schottenstein, LangChain

- Podcast: Latent Space
- Published: 2026-12-17
- Source: https://latent.space/p/langchain-agents
- Relevance: 5/5

LangChain founder Harrison Chase and executive Julia Schottenstein describe the company's move from an open agent harness into observability, continuous improvement and enterprise governance. They give first-party detail on an internal GTM agent, LangSmith Engine, agent identity and memory gaps, and commercial reach. Customer and revenue figures are company statements that this interview does not independently verify.

**Why it matters:** LangChain's claimed enterprise penetration and internal use show where agent infrastructure may capture value as agents become persistent. The interview identifies concrete constraints: tool permissions, personal versus shared memory, reliable feedback on goals, and selecting useful alerts from long-running traces.

## Signals

- **LangChain says its commercial customers include roughly one-third of Fortune 2000 companies, with most using agent observability products.** [01:03:08] _companies_capital_allocation; observation; medium confidence._ A company executive describes the share of Fortune 2000 customers and says commercial usage is concentrated in observability rather than the agent harness. The interview provides no contract, revenue or active-seat breakdown.
- **Schottenstein says LangChain assigned three engineers to an internal GTM agent that uses about 50 skills and combines customer calls, CRM, warehouse, Slack and email context.** [00:22:32] _agents_developer_tools; observation; high confidence._ She describes proactive customer-health and opportunity alerts, weekly forecast guidance and inbox triage. She says skills encode how to query live systems rather than storing rapidly changing data, and that the agent is treated as an internal product.
- **LangChain says enterprise agent identity and memory boundaries are unresolved enough that its current user-versus-organization memory placement still relies heavily on prompting.** [00:37:29] _agents_developer_tools; observation; high confidence._ The guests describe agents acting for users or with service credentials, the risk of personal information leaking into shared memory, and uncertainty about who may read stored context. They say they handle much of tool authorization, while memory routing remains a work in progress.
- **Chase says persistent agents need feedback about which goals and alerts matter, because proactive messages become harmful when they arrive too often or lack relevance.** [00:14:34] _agents_developer_tools; opinion; medium confidence._ He says messaging an agent's user is easy, but learning what deserves an interruption and how often requires memory and continued feedback. He cites a sales-agent design that organizes goals around processes people can critique rather than one agent per account.
- **LangChain describes LangSmith Engine as a persistent agent engineer that detects, groups and prioritizes problems in production traces.** [00:47:19] _agents_developer_tools; observation; high confidence._ The guests say Engine sits on LangSmith observability traces, clusters failures and gives severity, including context and code failures; they also discuss spotting prompt injection and unmet user requests. Broader automatic product changes remain an aspiration rather than a demonstrated capability.
- **LangChain keeps its LangGraph harness open source while selling the agent server, distributed runtime, state management and governance layers.** [00:08:02] _applications_business_models; observation; high confidence._ The guests distinguish the open runtime from proprietary LangSmith services with conversation threads, interrupts, queuing and horizontally scaled execution, framing the harness as code customers should control.
- **The host says LangChain is launching Raven One, a specialized model to inspect long agent trajectories, with up to five million tokens of traces and claimed much lower cost than Opus.** [00:01:29] _frontier_labs_models; observation; low confidence._ The introductory narration describes a two-step projection-and-decision design and calls it roughly 450 times cheaper than Opus. The interview does not provide benchmark methods or a separate confirmation from the LangChain guests.

## Changed Views Or Tensions

- LangChain reports broad commercial enterprise reach centered on observability, a stronger distribution position than open-source use alone would show.
- Enterprise memory access control remains a concrete unresolved design issue even for a leading agent framework vendor.

## Follow-Ups

- Verify the Fortune 2000 customer-share claim and distinguish paid production accounts from pilots.
- Track LangSmith Engine's demonstrated fixes versus alerts and proposed features.
- Look for published Raven One evaluations with cost and long-context methodology.
