# 🔬 A GPU for Biology — Adrian Veres & Sam Sinai, Dyno Therapeutics

- Podcast: Latent Space
- Published: 2026-12-17
- Source: https://latent.space/p/dyno
- Relevance: 5/5

Dyno Therapeutics researchers Adrian Veres and Sam Sinai explain how barcoded pools of viral capsids create parallel, organ-level training data in non-human primates, and say their Leap system can bypass a costly discovery screen for some new delivery targets. They describe a more mechanistic model for translating animal data, an agent layer for wet-lab scientists and collaborations on biological model evaluations. The performance and cost figures are company claims; the guests say Dyno's capsids have not yet entered human clinical testing.

**Why it matters:** The episode gives a concrete mechanism for improving the data bottleneck in biological AI: measure many designed variants and failures in one animal experiment, then use models to select a small validation set. The economic value depends on whether the claimed gains survive clinical translation, safety testing and manufacturing.

## Signals

- **Dyno says its Leap system can skip a primate discovery screen that ordinarily tests about 200,000 capsid designs and takes roughly a year and $1 million.** [00:06:33] _applications_business_models; observation; medium confidence._ The guests say Leap proposes a small set directly for validation from prior data, and roughly half of around 20 low-count attempts outperform designs they had previously seen. They distinguish skipping the initial discovery screen from skipping primate validation or human clinical work.
- **Dyno says DNA barcodes let it measure hundreds of thousands of distinct viral protein shells across organs in a single primate experiment, including designs that fail.** [00:18:04] _frontier_labs_models; observation; medium confidence._ Each capsid packages DNA identifying its own shell; sequencing tissue after exposure maps sequence to organ distribution. The team says it can control variant diversity and capture negative outcomes, unlike selection approaches that mainly recover survivors.
- **Dyno says its own delivery capsids have not yet been tested in humans, and that cross-species translation remains unproven for its current models.** [00:23:45] _applications_business_models; observation; high confidence._ The guests say primate work is still necessary because mouse delivery can fail to transfer, explicitly state that their current protein shells have not entered the clinic, and say their proposed mechanistic translation from monkey to human has not been proved.
- **Dyno is moving from sequence-only optimization toward a mechanistic model of receptor binding and capsid structure to guide translation and redesign.** [00:35:15] _frontier_labs_models; observation; medium confidence._ Sinai says the team combines animal and in-vitro measurements with structure-based models to identify which capsid interactions can change without breaking others. He calls this a gray-box approach and frames human translation as the thesis rather than an established result.
- **Dyno says its internal Phi agent layer lets experimental biologists run hundreds of model-assisted experiments without handling GPU allocation or model setup directly.** [00:55:19] _agents_developer_tools; observation; medium confidence._ The guests describe Phi coordinating biological models, compute and filters through prompts and feeding decisions back into physical experiments. They say the agent helps experts cover adjacent specialties, while the system still needs safeguards against costly bad recommendations.
- **Dyno says it released an open-weight protein design model with Nvidia and is prioritizing fast task-specific retraining over a single universal model.** [01:08:06] _frontier_labs_models; observation; medium confidence._ The guests describe Psi as a flow-matching model that trades some atom-level detail for cheaper scaling and control over binding or local protein changes. They say a new version is designed to fine-tune for a biologist's data within about 24 hours; no independent benchmark is supplied here.
- **Dyno says it works with OpenAI and Anthropic on evaluations of whether frontier models can solve expert viral-design tasks and predict biological functions.** [01:36:38] _policy_geopolitics_security; observation; medium confidence._ The guests describe using historical expert interview problems and staged viral-design predictions to compare models with human specialists and monitor capabilities relevant to biosecurity. They report rapid progress but provide no full benchmark protocol or independently checked scores here.

## Changed Views Or Tensions

- Multiplexed primate experiments give Dyno a specific data-generation advantage beyond model scale alone, if the company-reported results hold.
- Human translation remains the central unresolved test even after the company-reported discovery-screen savings.

## Follow-Ups

- Track the first human clinical testing of Dyno capsids and compare delivery and safety with primate predictions.
- Check published Leap results for the stated discovery-screen savings and validation hit rate.
- Look for independent evaluations of Psi and the bio-capability benchmark protocol shared with model labs.
