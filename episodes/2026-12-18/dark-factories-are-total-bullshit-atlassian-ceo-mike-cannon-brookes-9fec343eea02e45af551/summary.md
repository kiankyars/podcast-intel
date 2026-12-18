# Dark Factories Are Total Bullshit — Atlassian CEO Mike Cannon-Brookes

- Podcast: Latent Space
- Published: 2026-12-18
- Source: https://latent.space/p/atlassian
- Relevance: 5/5

Atlassian CEO Mike Cannon-Brookes explains how the company's Teamwork Graph supplies permissioned context to agents, reports graph scale and token savings, and describes a system that turns agent sessions into reusable organizational memory. He also discusses DX's developer productivity sample, an internal Story Factory that converts code changes into user-facing material, and the need to choose which AI-generated changes require human review. Latent Space says Atlassian sponsored and arranged the interview; the performance figures are company claims without methods or independent verification in the transcript.

**Why it matters:** Atlassian is positioning its existing work graph as an agent context layer across Jira, Confluence, Loom and external systems. If its reported token savings and retrieval quality hold in production, the graph could lower agent cost while strengthening product distribution. The interview also shows that code generation volume shifts bottlenecks to context, review and communicating changes to users.

## Signals

- **Cannon-Brookes says Atlassian's Teamwork Graph contains more than 250 billion objects and connections and has saved 20% to more than 40% of tokens on some equivalent agent tasks.** [00:22:40] _applications_business_models; observation; medium confidence._ He gives the aggregate graph size and describes permissioned retrieval of relevant work items, documents and external links. He says comparisons with and without the graph show token savings, but does not specify the tasks, sample or quality measurement.
- **Atlassian says it now ingests agent sessions into Teamwork Graph and converts their links and context into memories for later queries.** [00:25:04] _agents_developer_tools; observation; medium confidence._ Cannon-Brookes says the Teamwork Graph CLI can register hooks to send sessions, after which Atlassian reads their links and uses the resulting memories in subsequent context retrieval. He presents this as a way to improve answers and cost over time.
- **Cannon-Brookes says DX's engineering index draws on voluntary data from more than 300,000 developers across hundreds of organizations and can examine AI-generated code survivorship at line level.** [00:32:09] _agents_developer_tools; observation; medium confidence._ He describes combining survey responses with pull-request, cycle-time and token-cost measures, and says October showed a change in code survivorship while cautioning that one month is not a trend. The transcript does not state an exact October percentage.
- **Cannon-Brookes argues that agent-driven software factories need selective review rules because some changes are safe to automate while others require human judgment.** [00:45:18] _agents_developer_tools; opinion; high confidence._ He says the unresolved problem is deciding which changes need review, rejects fully opaque production of software, and recounts internal overnight agent runs that consumed thousands of dollars before producing work he discarded.
- **Atlassian built an internal Story Factory to turn pull requests and code into user-facing text, images and video as software output accelerates.** [00:14:07] _applications_business_models; observation; medium confidence._ Cannon-Brookes says faster code production has left more features without clear user awareness, so the system converts code changes into programmable assets for creative teams. He describes the internal workflow rather than measured adoption or revenue impact.
- **Cannon-Brookes says Atlassian is designing distinct workflows for pairing with an agent, delegating a task, conversing with it and allowing autonomous actions across its products.** [00:07:30] _agents_developer_tools; observation; medium confidence._ He describes the company's agentic multiplayer protocol and says each mode changes how an agent should appear inside Jira, Trello, Confluence and Loom, with different levels of human participation and control.

## Changed Views Or Tensions

- Atlassian claims its work graph can reduce agent token use materially on some tasks, making the existing collaboration corpus a potentially valuable context asset.
- As coding agents raise software output, review selection and explaining new capabilities to users may become more important bottlenecks.

## Follow-Ups

- Find the methodology and task mix behind Atlassian's 20% to over 40% token-savings claim.
- Read the DX AI SDLC Index for exact October code-survivorship figures and definitions.
- Track whether Teamwork Graph session memory improves task quality without crossing permission boundaries.
