# Literature update · December 15, 2026

A broad five-query arXiv Atom sweep covering November 11–December 15, 2026 (`238` new CS/AI/CL/LG/SE/MA/RO candidates) plus reconciliation of the November 19 Hugging Face `v0.9.0` release (`AHE-Beta`, `GUARD`, `ARISE`, `SkillBuffBench`) adds **24 papers** to the living bibliography (**376 papers** and **11 resources**) and **13 primary-source-checked records** to **Evidence Dataset v0.10.0** (**188 records, 155 distinct works, 88 scoped signals, 103 primary checks**).

## Reconciled from November 19 HF v0.9.0 (3 evidence records + 1 protocol-only bibliography entry)
- **AHE-Beta** ([2611.24924](https://arxiv.org/abs/2611.24924v1)): unchanged cross-executor transfer with a token-cost increase in the stated contrast.
- **GUARD** ([2611.23476](https://arxiv.org/abs/2611.23476v1)): hosted stagewise regret-guided RSI comparison where only the first-stage edit was promoted.
- **ARISE** ([2611.23588](https://arxiv.org/abs/2611.23588v1)): enterprise memory evolution exhibiting model/domain-specific reliability regressions despite positive suite averages.
- **SkillBuffBench** ([2611.22017](https://arxiv.org/abs/2611.22017v1)): protocol-only bibliography entry (no empirical signal included).

## Ten new primary-source-checked RSI & harness studies
1. **Waiting for Gödel** ([2612.06167](https://arxiv.org/html/2612.06167v1)): Separates editor vs target roles across 5 models and 3 benchmarks; self-modification improves validation task scores, but evolved editors do not consistently produce better edits than initial editors (though they use fewer tokens per edit).
2. **Mitigating Overfitting in RSI** ([2612.19209](https://arxiv.org/html/2612.19209v1)): Zero-extra-rollout MDL-Gate + calibrated LoRA RSI-Verifier lifts compact-shortcut rejection from 0.0% to 91.7% and cross-repo SWE-bench OOD resolve rate from 50.0% to 62.5% while halving regression breakage.
3. **SearchEvo** ([2612.15230](https://arxiv.org/html/2612.15230v1)): Seven-layer decomposition for open-web search Harness RSI; improves DRACO by up to 10.1 points, cuts tool calls up to 6.9x and cost up to 57%, with zero-shot transfer gains up to 15.9 points on ResearchRubrics.
4. **HarnessWorld** ([2612.15249](https://arxiv.org/html/2612.15249v1)): Online-updated World Model for multi-step lookahead harness search; outperforms exhaustive evaluation on AppWorld and ScienceWorld while cutting scored task executions by >60% and GPU hours by 42.9%–44.2%.
5. **HarnessWeaver** ([2612.16328](https://arxiv.org/html/2612.16328v1)): Two-timescale continual self-improvement via task-conditioned model routing and harness composition from a typed Living Pool; raises ALFWorld/Omni-MATH first-encounter success from 31.5% to 56.8% (+25.3 pts) with 21.9%–65.5% fewer online tokens on Omni-MATH.
6. **CoEvo-RSI** ([2612.06756](https://arxiv.org/html/2612.06756v1)): Long-horizon model–harness co-evolution using counterpart-effect scoring and outcome-weighted failure attribution across 40 rounds on 4 benchmarks.
7. **Which Failure Does an Intervention Repair?** ([2611.29290](https://arxiv.org/html/2611.29290v1)): Matched factorial study (~0.72M trajectories across 9 benchmarks, 4 models, 4 skill conditions, 4 harness levels, 3 budgets) showing interventions interact rather than add and self-evolving skills rarely beat short human-written skills or transfer across models.
8. **Demystifying the Autoresearch Harness (MLEvolver)** ([2611.28244](https://arxiv.org/html/2611.28244v1)): Isolates context folding (+19.2% over recency truncation) and selective skill deletion; reaches 72.7% medal rate on MLE-Bench Lite and 94% fast_1 on KernelBench Level 3.
9. **Evaluating RSI for Agent Token Efficiency** ([2612.22689](https://arxiv.org/abs/2612.22689v1)): Tests 5 RSI methods across 5 benchmarks with repetitions; only 3 of 15 method-benchmark pairs reduced tokens at equal or higher mean test quality (AFlow -79.7% on HotpotQA, RRSI -22.7% on ALFWorld).
10. **Robota-RSI** ([2612.13193](https://arxiv.org/html/2612.13193v1)): Unified harness pre-training, consolidation into native-tool skills, and per-task post-training for robot-use agents; raises Opus 5.5 success on 34 RoboDojo configs from 9.1% to 49.4% (-45.5% cost) and transfers across backbones and LIBERO-Long (56% → 80%).

## Ten additional broad-sweep bibliography additions
`RSI-Audit` (`2612.22670`), `RSI-Compass` (`2612.18769`), `RSI-Exam 1.0` (`2612.12838`), `Endless-Harness` (`2612.22220`), `Decide on a Copy, Act on Behalf` (`2612.20339`), `Thinker-RSI` (`2612.18668`), `R²SI` (`2612.11024`), `Evidence-Grounded Trajectory Diagnosis for Robot Harness Improvement` (`2612.05648`), `GameRecon` (`2612.08539`), and `AutoSECO` (`2611.30139`).

Evidence v0.10.0 preserves all previously published versions (`v0.1.0`–`v0.9.0`), the frozen 95-record survey snapshot, and the November 14 reading PDF. [Dataset card](dataset/v0.10.0/DATASET_CARD.md).
