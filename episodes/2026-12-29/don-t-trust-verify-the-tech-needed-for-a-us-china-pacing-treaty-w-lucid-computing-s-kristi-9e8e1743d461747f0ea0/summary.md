# Don't Trust, Verify: The Tech Needed for a US-China Pacing Treaty w/ Lucid Computing's Kristian Rönn

- Podcast: The Cognitive Revolution
- Published: 2026-12-29
- Source: https://www.cognitiverevolution.ai/don-t-trust-verify-the-tech-needed-for-a-us-china-pacing-treaty-w-lucid-computing-s-kristian-ronn/
- Relevance: 4/5

Lucid Computing CEO Kristian Rönn outlines a proposed verification stack for AI pacing agreements: identify chips and locations, attest which models run, monitor inference use, and detect hidden workloads. He describes the trade-offs of cryptographic proofs, trusted execution environments, and independent assurance nodes, then lays out Lucid's hardware testing and government red-team program. These are designs and reported initiatives, not a deployed treaty regime or demonstrated comprehensive verification.

**Why it matters:** An AI agreement becomes enforceable only if parties can test compliance without disclosing all model weights, prompts, or strategic capabilities. Rönn identifies a crucial gap between proving an approved model ran and proving no unapproved work ran alongside it. The planned red-team work will test whether the proposed components can withstand a state-level adversary.

## Signals

- **Rönn proposes AI pacing terms that cap compute used for automated AI research or lag internal deployment of newer models, instead of a blanket training pause.** [16:54] _policy_geopolitics_security; opinion; medium confidence._ He gives an illustrative split between external inference and internal AI R&D, but notes a classifier for research use could be jailbroken; an approved older-model rule could be easier to verify.
- **Rönn says cryptographic proofs could verify approved-model inference without revealing weights, while trusted execution environment attestation introduces trust in hardware vendors that rival states may reject.** [1:04:30] _policy_geopolitics_security; inference; medium confidence._ He describes zero-knowledge proofs as hardware independent and TEEs as dependent on an attestation service such as Nvidia's; he also flags proof overhead and possible bugs in prover and verifier code.
- **Lucid's proposed assurance node would combine independent proof checking with power, network, logging, and tamper-evidence signals inside a monitored data center.** [1:08:30] _infrastructure_energy; opinion; medium confidence._ Rönn describes an independently caged server that could verify cryptographic proofs and collect telemetry and camera feeds; he says no single signal can secure the whole system.
- **Rönn says proving that monitored GPUs are not running hidden workloads remains a separate and difficult verification problem.** [1:29:48] _policy_geopolitics_security; inference; medium confidence._ He proposes filling unused compute or memory capacity with verifiable work to reduce room for covert jobs, but presents this as one research proposal rather than a tested guarantee.
- **Rönn says Lucid has opened a multi-vendor Verifiable Studio and a red-team cluster with Sweden's RISE, inviting experts from ten other governments to test verification methods.** [1:32:48] _companies_capital_allocation; observation; medium confidence._ He says the first cluster gives researchers access to AMD and Nvidia hardware, and the RISE collaboration will test adversarial robustness; early red-team results are expected in months, while a mature reference architecture has no firm date.
- **Rönn hopes red-team results could support a joint government verification experiment in the second half of 2027, but says the technology's robustness and political buy-in are unresolved.** [1:37:51] _policy_geopolitics_security; forecast; low confidence._ He explicitly distinguishes near-term test results from a treaty-ready stack and says the proposed Verifiable Reference Architecture depends on what adversarial testing discovers.
- **Rönn argues that verifying safety classifications inside a trusted environment could expose flags and escalation metadata without revealing every underlying user prompt.** [1:21:29] _policy_geopolitics_security; opinion; low confidence._ He contrasts metadata-only escalation with current prompt inspection, but this is a proposed privacy design and would still depend on trusted implementation and governance.

## Changed Views Or Tensions

- Proving an approved model ran does not establish that no hidden workload ran on the same hardware.
- Cross-border AI verification needs adversarially tested combinations of hardware and software techniques, with trust assumptions exposed for each party.

## Follow-Ups

- Track publication of Lucid and RISE red-team results, attack success rates, and the proposed Verifiable Reference Architecture.
- Check whether chip-location and workload-attestation designs remain robust when hardware vendors or host states are adversarial.
- Watch for funded bilateral or multilateral verification experiments rather than treating a 2027 treaty exercise as committed.
