# When does a harness change transfer?

**31 December 2026 · Evidence release v0.12.0**

A positive score on the search tasks still leaves two questions open. Does the same edit help a different executor? Does the gain survive a change in what we measure?

## Changing the executor can reverse the result

[StreamEvolve, Table 4(c)](https://arxiv.org/html/2612.46088v1) moved a video-memory harness from Qwen3.8-27B to two other models without further evolution. The comparison below uses the initial harness on each target model.

| Target executor | Historical recall | Real-time perception |
| --- | ---: | ---: |
| Qwen3.5-9B | 6.3% → 23.6% | 40.7% → 32.7% |
| Gemini-3.1-Flash-Lite | 9.8% → 29.9% | 45.2% → 47.9% |

Retrieval tools were absent from the initial harness. With a human-designed harness as the baseline, the recall differences shrink to +1.4 and −0.5 percentage points. For an application that needs both past events and the current scene, measure both on the intended executor before retaining the bundle.

[RSIBench, Fig. 4](https://arxiv.org/html/2612.41450v1) changes a different variable. Each model keeps its own weights and moves a harness across domains. Across twelve directed transfers per model, average changes range from −0.89 to +5.00 points. Even the model with the best average lost ground on four routes. Since edits can affect both execution and future proposals, these comparisons leave the contribution of a changing proposer unresolved.

## How much evidence does a successful edit supply?

[EviMap, Table 4](https://arxiv.org/html/2612.48915v1) independently reran both the edit and its parent. Among the 23 prior all-failure cases, the unchanged parent still passed 31.9% of retests. Retest the baseline before calling an individual success a repair. [The Winner’s Curse, Table 2](https://arxiv.org/html/2612.35155v1) shows a related risk when selecting from more proposals using the same validation data.

Cost comparisons require the same care. [RSI-Galaxy, Table 1](https://arxiv.org/html/2612.41368v1) counts successful traces on jointly solved tasks. Its median turn reduction excludes unsuccessful attempts and evolution overhead. In [the token-efficiency study, §5.1](https://arxiv.org/pdf/2612.22689v1), three of fifteen method–benchmark pairs with a candidate tested in both runs reduced mean tokens without sacrificing mean test quality.

## Eleven new evidence records

Ten studies enter the bibliography. HER-Bench was already listed and gains an evidence record from v2. All figures below are author-reported. The [structured records](dataset/v0.12.0/records.jsonl) give controls, training boundaries, support excerpts and limitations.

| Study and source locator | Comparison | Interpretation limit |
| --- | --- | --- |
| [EviMap](https://arxiv.org/html/2612.48915v1) · Sections 3.3, 4.1 and 5.3, Table 4 | Of 63 selected edit–question pairs, the edit won 30 strict comparisons. Even among the 23 prior all-failure cases, the parent passed 31.9% of retests and the edit passed 50.0%. | These are selected pairs and repeated attempts. The 30 wins do not estimate a search-wide success rate or measure the value of the memory component alone. |
| [StreamEvolve](https://arxiv.org/html/2612.46088v1) · Sections 3.5 and 4, Table 4(c) | On Qwen3.5-9B, historical recall rose from 6.3% to 23.6% while real-time perception fell from 40.7% to 32.7%. On Gemini-3.1-Flash-Lite the two scores rose from 9.8% to 29.9% and from 45.2% to 47.9%. | The comparator lacks historical retrieval tools. Against the human-designed bundle, recall was 1.4 points higher on Qwen and 0.5 lower on Gemini. The contrast cannot isolate the effect of evolution from tool availability. |
| [SEAMS](https://arxiv.org/html/2612.44407v1) · Sections 3.2–3.3 and 4.1–4.3, Table 2 | On SWE-bench Verified, Muse resolution increased from 44.6% to 48.4% while execution tokens rose from 5.06M to 5.57M per task. Qwen3.5 rose from 59.4% to 60.0% with tokens falling from 1.48M to 1.46M. | The main Terminal-Bench score reuses selection tasks. The reported target execution counts exclude evolution cost. These seed contrasts bundle component selection and implementation changes. |
| [RSIBench (Pi)](https://arxiv.org/html/2612.41450v1) · Sections 3, 4.3 and 6, Figure 4 and Table 11 | Mean cross-domain lift over 12 directions was +5.00 points for Claude Opus 5, −0.89 for GPT-5.6-Sol and −0.53 for GPT-5.5. Even Opus had four declines and two ties. | One main search per model and domain. Shared proposal and execution code leaves the separate contribution of proposer evolution unidentified. This is distinct from Scale’s RSI Bench. |
| [RSI-Galaxy](https://arxiv.org/html/2612.41368v1) · Sections 3.1–3.3 and 4.2, Table 1 | Median assistant turns fell from 40 to 24, and median tool calls from 85 to 69 on matched successful traces. Turns fell on 75.6% of matched tasks. | The denominator excludes unsolved tasks. First-success costs omit failed retries and evolution, and this contrast precedes supervised training. It cannot establish lower end-to-end cost or effects of updating weights. |
| [LEAH](https://arxiv.org/html/2612.36154v1) · Sections 4 and 5.2, Table 3 | LEAH averaged 95.95% success (SD 2.36) on ALFWorld compared with 90.23% (SD 3.21) for on-demand PPO. | Both policies are trained. This comparison estimates a difference between training procedures and cannot support a frozen-executor inference-time editing claim. |
| [Double-Checked Acceptance](https://arxiv.org/html/2612.35155v1) · Sections 3 and 5, Table 2 and Figure 3 | The pooled greedy arm’s mean change in held-out solve rate shifted from +2.67 points at two proposals to −2.83 at sixteen. Its estimated confirmation bias rose from 1.95 to 5.33 points. | The comparison varies proposal count and therefore search effort. It concerns one benchmark and backbone. The cross-fit guarantee assumes a fixed candidate pool and fresh independent tasks. |
| [RSI-Kernel](https://arxiv.org/html/2612.33075v1) · Sections 2 and 3.2, Table 4 | In the long QuantMatmul ablation, P1 gained 0.54 benchmark points over P0, winning five of five repeats in one order and four of five in the other. The two arms evaluated 24 and 32 candidates respectively. | This is a policy comparison on one hardware workload. Equal token ceilings allow different candidate counts. The contrast does not establish continued gains over generations. |
| [HAREES](https://arxiv.org/html/2612.45020v1) · Sections 3, 5 and 6, Tables 1–2 | The reported geometric mean speedup over full thinking was 2.8× across the six model–dataset settings. Individual speedups ranged from 1.1× to 5.4×. | The probes require training and the speedups depend on hardware and the chosen accuracy target. These measurements do not establish transfer of a single configuration to new devices. |
| [Spatial-RSI](https://arxiv.org/pdf/2612.42406v1) · Abstract and Table 2 on PDF page 7 | For Gemma-4-31B, Spatial-RSI averaged 68.4 versus 63.2 for SpatialClaw on SPBench, MindCube, VSI-U and DSI. DSI was 66.2 versus 63.2. | Table 2 covers a subset of the nine main benchmarks. The full systems differ in more than their verifier. Results across backbones alone do not establish unchanged harness transfer. |
| [HER-Bench](https://arxiv.org/html/2612.09903v2) · Sections 3.3–3.4 and 4.1–4.2, Table 2 | For the Opus 5.5 / Claude Code builder, H3 raised the overall score from 2.22 to 2.72 out of four while the idea score fell from 2.73 to 2.67. | One trial per task does not characterize variance. Task-type scores can move in different directions, and the judge is model-based. |

## Coverage and corrections

Four arXiv queries covering December 8–31 returned 581 unique IDs at the UTC retrieval times. The latest returned submission was December 30. Of 406 earlier arXiv works, 19 had revisions dated within the window. We updated [SkillBuffBench v3](https://arxiv.org/html/2611.22017v3), [Social Harness v2](https://arxiv.org/html/2612.08766v2) and [HER-Bench v2](https://arxiv.org/html/2612.09903v2). Prior claims remain tied to their inspected versions. The other 16 revisions await a decision on migration. Search coverage is selective.

The [search log](dataset/v0.12.0/search-log.json) reconciles the December 15 release against its parent. It added 45 papers and ten records. The frozen v0.11.0 log included stale counts and keys. The new [correction log](dataset/v0.12.0/corrections.json) also records eight exact-text repairs, one refreshed HTML hash and one upgrade from abstract to PDF support.

The bibliography contains 431 papers and 11 resources. The [evidence release](dataset/v0.12.0/DATASET_CARD.md) covers 209 category–source records from 176 works, including 124 targeted AI-assisted source checks, 85 inherited records and 109 scoped observations. Independent human adjudication and experimental replication are not claimed. The 95-record historical atlas remains unchanged.

The [posted preprint](https://doi.org/10.20944/preprints202610.2293.v3) dates to December 2. The [author PDF](paper/Harness_RSI_Preprint_2026-11-14.pdf) dates to November 14. Neither contains this December 31 release.
