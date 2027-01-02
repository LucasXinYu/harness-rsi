# What transfers with an agent harness?

January 1, 2027 · [Evidence v0.13.0](dataset/v0.13.0/DATASET_CARD.md) · [Screening log](dataset/v0.13.0/search-log.json)

A controller installed on a new host, a rubric used for a new round of optimization and a learned editor applied to an empty memory bank test different claims. To compare them, first identify what crosses the boundary and what can still change after arrival.

AnchorOpt installed the same controllers on four hosts. RHE reran search on the target, where importing every available rubric hurt performance. ICME tested reuse twice, once with an empty bank and once with writing disabled. These designs separate a reusable procedure from the information it previously accumulated.

## What moves to the next task or model?

### [AnchorOpt](https://arxiv.org/html/2612.25069v1) · Sections 3 and 4.1, Table 5, Appendix C.5

AnchorOpt installs a portfolio of runtime controllers at specific decision points in an agent harness. Freeze the 11 controllers learned on Granite 4.2-30B and deploy them on four other hosts without target-specific selection.

Test gains were 19.0 percentage points on Gemma 4 12B, 4.8 on Granite 4.2-8B and 3.3 on MiniMax M2.5. Qwen3.6-35B stayed at 32.1% with and without the portfolio. Gemma and MiniMax have five matched test blocks. Granite 4.2-8B and Qwen have one reported result after agreement checks. The source portfolio does not help every host.

### [RHE](https://arxiv.org/html/2612.33053v1) · Sections 3.2–3.4 and 4.4, Table 4, Appendix D.2

RHE transfers behavioral rubrics extracted on SWE-bench Verified to guide harness evolution on AppWorld. It leaves source code and trajectories behind. Compare target-only evolution with importing all 40 rubrics or a subset chosen by humans or a model before held-out testing. Run evolution again on AppWorld in each condition.

AppWorld held-out success was 60.49% with target-only evolution and 59.26% with all 40 rubrics. Six human-selected rubrics yielded 61.60% and eight model-selected rubrics yielded 61.11%. The gains for selected subsets are small. They depend on further target-side search and do not establish unchanged transfer.

### [ICME](https://arxiv.org/html/2612.49604v1) · Sections 4.2–4.3 and 5.2, Appendix C.3, Table 8(a–b)

ICME trains a memory editor from feedback on its patches while keeping the actor fixed. Separate tests transfer the editor or the memory it produced. Freeze both editors during transfer. Start with empty banks for editor transfer. Disable writing and match token budgets for the separate bank comparison.

On unseen ALFWorld queries, utility at step 32 rose from 0.598 to 0.679 with the learned editor. In the separate read-only comparison, utility was 0.604 for the fixed-editor bank and 0.678 for the ICME bank. These tests change different objects. Their gains cannot be added. The editor required training and the comparisons do not establish indefinite retention.

## What did the performance gain cost?

### [EvoCost](https://arxiv.org/html/2612.50163v1) · Sections 3.3 and 4.1–4.2, Table 1(a)

EvoCost uses execution traces to propose cost-saving patches to mini-swe-agent. Each stage tightens the minimum score and required cost reduction. Develop and validate on 16 tasks per benchmark. A rejected patch leaves the incumbent and stage unchanged. Score the selected harness on the remaining tasks.

On the Data Agent Benchmark, mean API cost per task fell from $0.0224 to $0.0173 and accuracy fell from 53.41% to 52.27% relative to the unmodified harness. The cost covers held-out execution only. Across four benchmarks and three backbones, cost fell in all 12 comparisons but the score held or improved in only ten.

### [BOXBOX](https://arxiv.org/html/2611.09218v4) · Sections 4.2–4.3 and 5, Table 1

During a long optimization run, the agent triggers a harness review, validates changes and reloads the harness while retaining the task workspace. Compare agent-triggered revisions with Harness Scaling, which delegates revision to an external controller. Aggregate best correct speedups geometrically over runs and harmonically over tasks.

Speedup at four hours rose from 1.539× with Harness Scaling to 1.702× with BOXBOX. Mean model-call cost per run rose from $12.98 to $16.41. The time budget was equal but spend differed. The comparison measures within-task adaptation and leaves transfer to future tasks open.

### [NavRSI](https://arxiv.org/html/2612.25663v1) · Sections 4.1 and 4.4, Table 5

NavRSI uses a Pareto frontier to guide edits to five harness hooks. NavSkill supplies reusable search guidance. Reevaluate frontier candidates on validation data and test the selected harness once. Compare the best harness per variant with and without NavSkill.

Adding NavSkill raised utility from 0.84 to 0.92 and the aggregate score from 1.49 to 1.51. Token efficiency fell from 0.64 to 0.61 and tool-call efficiency from 0.33 to 0.29. Safety stayed at 1.00. Both efficiency metrics are normalized scores where higher is better. The selected harnesses differ, so this comparison does not isolate a single edit or measure raw cost savings.

## Which weights change?

### [JIT-Agent](https://arxiv.org/html/2608.25593v3) · Sections 4.1–4.2 and 5.3, Table 3

JIT-Agent trains a harness generator with supervision and preference data. At deployment the generator stays fixed while execution feedback can change the harness. Train on customization, repair and evolution examples with matched preference comparisons. Evaluate full harness systems within each fixed executor group.

On DeepSearchQA, JIT-Agent scored 85.1 versus 79.6 for Claude Code. Mean tokens per case were 507,000 versus 625,000 and API cost was $0.066 versus $0.088. On AgentIF, JIT-Agent scored lower than Claude Code (63.8 versus 66.9) despite lower API cost ($0.097 versus $0.114). These costs exclude generator training. The comparison does not isolate the generator or demonstrate recursive training at deployment.

### [Emerge-Harness (Skill4Harness)](https://arxiv.org/html/2612.22178v2) · Sections 3–4 and 6.4, Table 6

A task agent selects manipulation skills. Skill4Harness retrains the corresponding LoRA experts on accepted rollout intervals while the shared backbone stays fixed. Filter intervals for length, visibility and skill consistency, then check intermediate actions and task completion with a vision-language model. Add 1,800 accepted intervals per round to the training pool.

Overall success was 89.3% before adaptation, 92.5% after round one and 93.5% after round two. Camera perturbation success fell from 86.6% to 83.6% in the second round. The action experts change their weights. These rounds do not isolate an improvement in the skill selector or the review procedure.

## Scope of this release

Six additions and two revised entries bring the bibliography to 437 papers and 11 resources. Eight new comparisons bring the evidence set to 217 records from 184 works. These are author-reported results with targeted AI-assisted checks. No replication or independent human adjudication is claimed. The 95-record survey snapshot is unchanged.

The search attempted December 24 through January 1. Three arXiv queries completed. The agent memory, skill and workflow query failed after rate limits and a network error. Supplementary title screening and the earlier queue supplied additional leads. The last complete search date remains December 31, 2026.
