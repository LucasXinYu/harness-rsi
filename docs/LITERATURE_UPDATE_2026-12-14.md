# Literature update · December 14, 2026

Five source-checked studies bring the living bibliography to 352 papers and 11 resources.

The additions sharpen five concrete aspects of evolving agent harnesses: continual memory for the harness optimizer itself, structured multi-surface workflow search, multi-evaluator admission for shared coding skills, policy-key confinement against cross-context disclosure drift, and human-steered skill consolidation. No new literature category is needed.

## Self-Improvement Memory Enables Continual Recursive Self-Improvement

Maintains a Self-Improvement Memory (SIM) ledger for the harness optimizer rather than the task-solving policy, grouping edits by recurring harness problem and recording rationales, predicted and observed outcomes, and evaluation context.

Across four domains, SIM achieved higher final scores than harness-only and root-cause-only continuation in cross-dataset and pairwise cross-model comparisons. Across ten independent source runs in coding, paired continuations with SIM improved final scores by an average of 2.36 points over harness-only continuation ($p=0.003$). Continual gains depend on benchmark compatibility and reliable target evaluation. [Primary text](https://arxiv.org/html/2611.18856v1), Abstract, Sections 3.2–4.4 and Limitations.

## SWO: Structured Workflow Optimization for Self-Improving AI Agents

Equips a workflow meta-optimizer with structured failure evidence, an explicit editable-surface representation over prompts, tools, workflow scaffolding and executable code, and cross-iteration optimization memory.

Across the tau-bench benchmark family and VitaBench, SWO achieved up to a 21.0-point Pass^1 improvement on tau-bench and a 6.7-point improvement on VitaBench while reducing optimization-token usage by approximately 17.4% and 27.3% versus unconstrained native-agent self-optimization. Gains depend on evaluation-suite coverage and stopping criteria. [Primary text](https://arxiv.org/html/2612.06334v1), Abstract, Sections 3.2–5.1 and Appendix A.

## Verified Experience and Shared Skills for Safe, Speedy, Self-Evolving Coding Agents (S-Code)

Distills a candidate Experience only when a previously failing check passes after an edit, admits it to later sessions after approval, and promotes shared Skills across agents only after two independent evaluators report qualifying results while model weights and agent code stay fixed.

On recurring coding and terminal tasks, Experiences raised success over no memory by 10.6 and 12.0 percentage points at two call budgets (significant after Holm correction), used 22 to 23% fewer model calls per solved task, and exceeded summary memory across suites. Gains were largest on targets sharing the source procedure and smaller on adapted subsets of nine public benchmarks. [Primary text](https://arxiv.org/html/2612.07455v1), Abstract and Sections 3.1–4.8.

## Learned Behavior as Ambient Authority

Measures cross-context disclosure drift when self-evolving LLM agents reuse learned procedures and memory notes under benign task-completion rewards, then binds each learned artifact to the episode's authorization policy key (role, purpose, consent state) and filters by label before ranking.

Across six open models (7B to 32B), six generations of unconfined learning multiplied policy-denied data releases by 1.7 to 3.2x (59% to 79% after the first consolidation). Enforced confinement matched pre-learning behavior across all 3,672 out-of-context comparisons, whereas prompt-only scope notes removed only 30% to 64% of drift, at a cost of 2 to 8 percentage points lower raw task completion (policy-compliant completion remained non-inferior within three points). [Primary text](https://arxiv.org/html/2612.07857v1), Abstract, Sections 3–5.4 and Section 8.

## SkillContour: Steering Agent Skill Consolidation with Behavioral Evidence

Provides a mixed-initiative review workflow aligning source patches, consolidated skill instructions and execution behavior through progressively disclosed comparisons, allowing reviewers to revise group membership, re-synthesize skills and replay outcomes before commitment.

A controlled user study with 14 participants reported stronger perceived support for diagnosis and refinement than text-based review, and a complementary technical evaluation reported higher downstream task performance than automatically consolidated and text-reviewed skills. Human review introduces manual oversight overhead compared to autonomous consolidation. [Primary text](https://arxiv.org/html/2612.10097v1), Abstract and Sections 4.1–5.4.

## Search and curation

Targeted arXiv searches and primary-text verification covering November 11–December 14, 2026 added five source-checked studies. These searches are targeted and do not establish exhaustive coverage.

Evidence v0.9.0 contains 175 category–source records from 142 works, 75 scoped observations and 90 targeted AI-assisted primary-source checks. The other 85 records retain their inherited review status. No independent human adjudication or experimental reproduction is claimed. [Dataset card](dataset/v0.9.0/DATASET_CARD.md).

This release also adds a direct Hugging Face dataset link and inline BibTeX citation blocks to the repository README. Previously published datasets (`v0.1.0`–`v0.8.0`), the original 95-record atlas, the November 14 reading PDF and the posted preprint retain their independent version dates.
