# The Death of Human Code Review? — Greptile CEO Daksh Gupta

- Podcast: Latent Space
- Published: 2026-12-24
- Source: https://latent.space/p/greptile
- Relevance: 5/5

Greptile CEO Daksh Gupta gives first-party scale and operating details for automated code validation. He says Greptile reviews about 2% of daily GitHub pull requests for 10,000 companies, uses a mix of open and frontier model inference, and auto-approves about 15% of changes in aggregate. He argues that low false-positive rates matter because coding agents tend to implement every reviewer suggestion, and that a large corpus of real pull requests supports model routing and regression testing. The company-reported figures are not independently audited in the interview.

**Why it matters:** Code review is moving from advice for a human to a gate in automated software delivery. That raises the value of reviewer precision, independent evaluation, and validation cost, while creating a potential data advantage for vendors that see many real changes. Gupta also distinguishes Greptile's approval from a customer's separate merge automation, an important operational boundary.

## Signals

- **Gupta says Greptile now handles about 2% of daily GitHub pull requests across roughly 10,000 customer companies and about 22,000 teams.** [00:04:54] _agents_developer_tools; observation; medium confidence._ He gives the pull-request share and customer count, names NVIDIA, Coinbase, and Scale as customers, and explains the team count differs from company count. These are self-reported usage figures, with no denominator or period audit in the episode.
- **Gupta says low precision in AI code review can actively worsen code because coding agents tend to implement false-positive findings rather than ignore them.** [00:08:14] _agents_developer_tools; observation; medium confidence._ He says automated writers often resolve every reviewer comment, turning overly defensive suggestions into unnecessary code; Greptile therefore treats precision nearly as seriously as recall.
- **Greptile says its broad pull-request corpus underpins segmented bug evals, limited live experiments, and lower-cost model combinations for validation.** [00:49:31] _agents_developer_tools; observation; medium confidence._ Gupta describes millions of changes in its eval corpus, internal regression checks, and cautious A/B testing before routing production traffic. He also acknowledges that enterprise bugs differ from public-repository bugs; the episode provides no independent recall or precision results.
- **Gupta says each Greptile validation task uses roughly 80% open-model and 20% frontier-model inference, rather than assigning separate pull requests to one model type.** [00:54:56] _frontier_labs_models; observation; medium confidence._ He explicitly corrects the interpretation that 80% of PRs are reviewed solely by open models and describes a mixed pipeline per review. The episode does not specify token versus dollar accounting for the split.
- **Gupta estimates Greptile auto-approves about 15% of customer changes overall, reaching about 50% at some customers; customers can then configure separate automatic merging after other checks pass.** [00:59:44] _agents_developer_tools; observation; medium confidence._ He first calls the changes auto-merged but clarifies that Greptile itself auto-approves, while customers may connect that approval and green CI to a merge rule. He excludes higher-risk changes such as payment flows from the current target.
- **Gupta says Greptile is expanding code validation toward security checks and considering broader software-factory infrastructure rather than treating code review as a fixed product boundary.** [01:17:24] _companies_capital_allocation; forecast; medium confidence._ He says the company already catches some security issues and expects security to become a much larger focus, while enterprise coding-agent adoption also strains CI and other delivery infrastructure. These are strategic intentions, not completed product claims.

## Changed Views Or Tensions

- Independent code validation may become a control point for agent-written code, where a small precision advantage affects whether teams trust automatic approval.
- A large, varied corpus of real changes could support cheaper model routing and better regression tests, though the claimed performance advantage needs independent validation.
- Actual automation requires a clear distinction between a validator's approval and the customer's merge policy.

## Follow-Ups

- Verify Greptile's reported pull-request share and approval rates against GitHub or customer data, including downstream defect and revert rates.
- Compare independent code reviewers on enterprise repositories with measured precision, recall, latency, and cost per reviewed change.
- Track whether Greptile's security expansion produces distinct detection capability or merely broader positioning.
