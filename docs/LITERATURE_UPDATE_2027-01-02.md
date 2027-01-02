# What did the harness fix, and what broke?

January 2, 2027 · [Evidence v0.14.0](dataset/v0.14.0/DATASET_CARD.md) · [Screening log](dataset/v0.14.0/search-log.json)

A higher average can hide losses on previously solved tasks. Where the study design permits it, ask which tasks changed outcome, how often the original failure recurred, and how much extra work the edit required. The comparisons below use different tasks and denominators.

## Which successes changed hands?

### [TransHarness](https://arxiv.org/html/2611.33757v3) · 2611.33757v3

TransHarness derives intervention rules from paired successes and failures. It checks when each rule fires on other source tasks and reviews its proposed correction before freezing the selected rules. Use 300 trajectories from 100 source tasks. Screen policies by replay, then require a supported diagnosis, independence from the source solution and task-grounded actions. Freeze before evaluation.

TransHarness solved 259/339 executions versus 248/339 for Mini-SWE alone. The 11 extra successes combine 44 recoveries and 33 regressions. The task-bootstrap 95% interval for the gain spans −2.4 to +8.8 percentage points. One repeat tied. The 132.7 million construction and validation tokens came from a separate run with 14 archived pairs. Other methods used different search budgets.

**Controls.** Mini-SWE and DeepSeek V4.1 Flash (1017) in both arms, 113 DeepSWE v1.1 tasks repeated three times with common execution limits, outcomes paired by task and repetition. See Sections 3.3 and 4.1–4.3, Tables 2, 10 and 11.

### [Elicitation or Expansion?](https://arxiv.org/html/2610.27889v1) · 2610.27889v1

Meta-Harness searches for a shared way to build prediction context on three classification datasets. The study compares a few-shot baseline with the selected harness, rebuilding memory for each repetition. Claude Opus 5 proposes up to two candidates per iteration for 20 iterations. Select by mean validation accuracy with equal dataset weights. The static tasks reuse the validation set for selection.

Reported pass@1 increased from 82.08% to 84.66%. Yet the number of test items solved at least once in 64 attempts fell from 203/212 to 201/212. Three items entered the solved set and five left. Coverage at a finite attempt budget cannot establish the model’s capability ceiling. Preparing memory once and reusing it gave 86.34% pass@1 and 92.45% pass@64. Equal attempt counts do not establish equal token costs.

**Controls.** GPT-OSS-20B at medium reasoning effort and temperature zero, common preparation pool, 212 Symptom2Disease test items with 64 attempts per item. See Sections 3.1 and 4.1, Appendix B.2, Tables 1, 3 and 4.

## Does a fix still fit the next task?

### [Retrospective adaptation](https://arxiv.org/html/2610.34938v1) · 2610.34938v1

Claude Code proposes persistent edits after a session. The researchers selected changes and copied the resulting files unchanged to later issues in the same repository. Choose proposals with a specific repeated action and verify that another issue can reproduce the problem. Evaluate five fresh sessions per arm and include unrelated controls for three adaptations.

On one SymPy issue a test-runner instruction reduced attempts to use unavailable pytest from 5/5 sessions to 0/5. On an unrelated Sphinx control issue a known-failures file with a CLAUDE.md instruction increased baseline comparisons from 0/5 to 4/5. The two cases use different edits. Only seven of 13 targeted events were informative. Recurrence counts capture extra work, not token savings. The grouping was retrospective and labeling was not fully blind.

**Controls.** Claude Code 2.1.295 with Opus 5.5, same issue prompt and container setup within each event, outcome is repeated work rather than issue resolution. See Sections III–V, Table II.

### [EMHO-Merge](https://arxiv.org/html/2610.08432v2) · 2610.08432v2

EMHO keeps traces even from rejected edits. When a shared revision helps some episodes and harms others, EMHO-Merge allows one repair to narrow when the behavior applies. Optimize for ten iterations. Accept a candidate only if search success strictly improves. Use a separate half of the episodes to assess the selected harness.

On navigation, pooled EMHO improved mean search success from 54.4% to 61.1% while held-out success fell from 66.7% to 62.2%. EMHO-Merge reached 75.6% held out, tying the mean for separate subtask harnesses. These are reported subtask averages. On Visual, the merged harness scored 70.0% versus 76.7% for separate harnesses. The authors estimate about four hours per subtask evaluation per iteration on one A6000.

**Controls.** EmbodiedBench navigation with Qwen3.8-27B-FP8, Base, Visual and Long subtasks, compare a single pooled harness with and without gain–loss repair. See Sections 3.1–3.2, 4.1, 4.3 and 6, Table 2(a), Appendix D.

### [RecoverScope](https://arxiv.org/html/2612.49571v1) · 2612.49571v1

RecoverScope tests recovery skills on paired branches after failed grasps. At deployment it uses a frozen skill only when the physical state falls inside its verified scope. Otherwise it retries. Compile on three RoboCasa tasks using Qwen3.8-27B. Screen for support, gain and harm across 34 failure checkpoints and 306 branches. Reuse the library unchanged on Qwen4-35B-A3B.

On 140 paired RoboCasa episodes the transferred library reached 40.0% success versus 29.3% for fixed retry, with 19 wins and four losses. Mean time rose from 143.9 to 211.5 seconds per episode. This transfer covers seven open-top tasks. A separate LIBERO-plus test used libraries compiled for the target robot. On Qwen4 the gate made zero interventions and tied fixed retry at 33.3% over 60 episodes.

**Controls.** shared perception, primitives and handoff verifier, seven unseen open-top RoboCasa tasks with 20 paired seeds each, Qwen4 low reasoning effort for the transfer comparison. See Sections III-C–D and IV-A–C, Tables I and III.

## Scope of this release

Four additions and one revision bring the bibliography to 441 papers and 11 resources. Two studies came from the earlier queue. Five new comparisons bring the evidence set to 222 records from 189 works. These are author-reported results with targeted AI-assisted checks. No replication or independent human adjudication is claimed. The 95-record historical atlas is unchanged.

All four arXiv queries returned in full for December 24 through the January 2 check, including the previously interrupted memory and workflow search. The search log records the query times. A [benchmark replay study](https://arxiv.org/html/2612.44186v1) tested a repaired simulator with fixed agent calls. We excluded that contrast from the agent-edit evidence.
