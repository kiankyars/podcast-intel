# How Clay Builds GTM Agents — Jeff Barg, Head of AI

- Podcast: Latent Space
- Published: 2026-11-26
- Source: https://lspace.beehiiv.com/podcast/s/latent_space_the_ai_engineer_podcast/how_clay_builds_gtm_agents_jeff_barg_head_of_ai
- Relevance: 4/5

Clay head of AI Jeff Barg explains the unit economics and operating constraints of running sales research agents at table scale. He also describes planned automatic model selection and early exploration of smaller, post trained models.

**Why it matters:** Clay’s experience gives concrete tests for agent application economics. Cheap broad screening can expand the number of prospects reviewed, but inference bursts, provider limits and task level routing determine what customers actually receive.

## Signals

- **Barg estimates that a narrow qualification pass across Clay’s 40 million company records could cost about $1,500 in model inference.** [00:31:18; 00:31:25; 00:31:37; 00:31:47; 00:31:58] _applications_business_models; inference; medium confidence._ He describes a thought experiment using about 1,500 input tokens per company and a quoted $42 per billion token price for a decision model. His stated $1,500 total is arithmetically inconsistent with applying both figures across 40 million companies, which would imply about $2,520 before other costs. He says Clay has not used that model in production. Data preparation, enrichment, validation and outbound work are outside the estimate.
- **Clay plans automatic model routing because Barg says most users dislike having to choose a model.** [00:34:16; 00:34:41; 00:34:50; 00:35:28; 00:36:12] _agents_developer_tools; forecast; medium confidence._ He says the product will retain manual selection for customers who want it, including sophisticated agencies. Routing can use a different model for each task, but Barg gives no production result showing better quality or lower spend from the planned mode.
- **Clay’s table based agent workload can launch tens of thousands of concurrent research jobs and hit inference limits abruptly.** [00:46:03; 00:46:25; 00:46:41; 00:46:48; 00:46:56; 00:47:12] _infrastructure_energy; observation; medium confidence._ Barg offers a 50,000 company enrichment table as an example. The team invested in tracing, throttling, pause and resume behavior, and customer fairness when large jobs arrive. He says Clay did not have a universal second inference provider ready as a fallback at interview time.

## Changed Views Or Tensions

- A low per record model price does not by itself solve fairness and capacity when customers submit large tables together.

## Follow-Ups

- Test actual cost per verified qualified lead and downstream conversion from broad screening.
- Watch the planned router’s task quality, spend and manual override rate.
