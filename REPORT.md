# Four-model local AI benchmark — final comprehensive findings

**Date:** 29 December 2026. **Hardware:** MacBook Pro M5 Max, 48 GB unified memory. A total of 1,028 matched local task records (257 tasks per model across four models) were recorded. Completed coding responses were independently graded; incomplete attempts remain separately identified. Four unassisted app builds were graded before feedback; four feedback-assisted revisions are a separate secondary experiment.

## Executive verdict
Muse led this matched suite with 246/257 correct (95.7%); Mistral was close at 244/257 (94.9%), Inkling 236/257 (91.8%; nine cutoffs), and Qwen 231/257 (89.9%). Inkling led coding with 40/47 graded, Muse 38/48, Mistral 37/48 and Qwen 36/48. For rapid everyday iteration, Qwen4 Splash is the default. Mistral 5 Nano is stronger on the measured reasoning/retrieval/tool accuracy tasks yet slower. Muse Glimmer 1.5 was the fastest app builder and tied or led in reasoning and tool accuracy in the original cohort; its larger admission memory profile and slower long-prompt completion matter. Inkling 2 Mini was competitive on completed reasoning cases but much slower with more cutoffs under the shared budget. No claim that any is universally smarter or equivalent to frontier cloud models.

## Experimental design
Frozen 257 tasks/model = 140 ARC/BBH/GSM8K/MATH-500 reasoning, 48 HumanEval+/MBPP+ official EvalPlus subsets, 59 controlled native-tool workflows, 10 RULER-inspired retrieval tasks spanning 4K, 16K, 32K, 64K and 128K budgets. Tool checks verify calls and resulting controlled fixture state, not actual account capability. Requested Low thinking and recorded native token behavior; temperature zero; same exact prompt registry, model-specific quantization/draft, context profiles and actual token counts disclosed in archived run variants. For direct reasoning/coding and app generation, completion cap was 24,576 tokens. Tool turns were capped at 12,288 output tokens, with a 10-call/10-turn budget; retrieval responses were capped at 4,096 tokens. Cutoffs are not model wrong answers; counts of correct/planned show both accuracy and completion. One worker at a time, full GPU use after safe admission, distinct CPU/RAM/swap/pressure/thermal guardrails. No duplicate model copies, no production changes.

All four used experimental Splash PR #1483 (commit 4a1369eb), with model-specific DFlash2 drafts and quantized weights: Qwen Q4_K_M, Mistral UD-Q4_K_XL, Muse INT4-Q4_K and Inkling UD-Q4_K_M. Runtime settings and memory admission budgets were model-specific. The four-model test is the only cohort in this report.

## Original freshly matched cohort
| Model | Reasoning | Code sanitized | Code raw | Tools | Retrieval | Correct/planned* | Cutoffs |
|---|---:|---:|---:|---:|---:|---:|---:|
| Qwen4 Splash | 133/140 | 36/48 | 0/48 | 55/59 | 7/10 | 231/257 | 0 |
| Mistral 5 Nano | 139/140 | 37/48 | 35/48 | 58/59 | 10/10 | 244/257 | 0 |
| Muse Glimmer 1.5 | 139/140 | 38/48 | 38/48 | 59/59 | 10/10 | 246/257 | 0 |
| Inkling 2 Mini | 136/140 | 40/48 | 40/48 | 56/59 | 4/10 | 236/257 | 9 |

*The aggregate correct/planned count weights every task equally; it is not a general intelligence score or a leaderboard submission. Strict raw and official sanitized code scores are separate; the latter uses the official EvalPlus sanitizer consistently for every model. Inkling had 47 natural coding outputs, with one cutoff unscored. Actual planned denominators retained. Qwen’s raw score reflects Markdown wrapping among other failures.

Inkling reasoning: 136/139 graded, one output cap of 24,576 (2,190s, no final answer). Tools 56/58 graded plus one turn cutoff. Retrieval 4/4 graded plus six length cutoffs. Distinguish successful generation, grading and final task completion.

### Shared-correct timed comparisons (original)
Median group seconds calculated over exact shared-correct tasks; ratio separately median of per-task opponent/Qwen wall ratios. Not ratio of medians.
| Comparison | Category | n | Qwen s | Opponent s | Paired opponent/Qwen |
|---|---|---:|---:|---:|---:|
| Mistral | Reasoning | 133 | 3.24 | 12.32 | 3.79 |
| Mistral | Coding | 35 | 4.40 | 13.44 | 3.05 |
| Mistral | Tools | 54 | 4.63 | 10.52 | 2.46 |
| Mistral | Retrieval | 7 | 19.73 | 54.67 | 2.42 |
| Muse | Reasoning | 132 | 3.23 | 3.12 | 1.02 |
| Muse | Coding | 35 | 4.63 | 3.43 | 0.67 |
| Muse | Tools | 55 | 4.649 | 3.466 | .846 |
| Muse | Retrieval | 7 | 19.73 | 68.48 | 3.47 |
| Inkling | Reasoning | 132 | 3.23 | 24.52 | 7.32 |
| Inkling | Coding | 35 | 4.40 | 26.36 | 4.74 |
| Inkling | Tools | 54 | 4.687 | 21.17 | 4.607 |
| Inkling | Retrieval | 3 | 16.61 | 110.32 | 8.02 |

Muse reasoning decode median 64.51 vs Qwen 51.23 TPS, near-tied end-to-end; Muse both 128K retrieval cases passed at ~292/299s. Inkling reasoning 12.23 vs Qwen 51.23 TPS. Muse minimum admission 17 GiB + 2 GiB reserve compared with Qwen 13+2 GiB in this profile; these are configured budgets not measured total model memory. Small retrieval sample especially Inkling n=3 limits generalization.

## Primary recipe-app challenge: unassisted first submissions

Same frozen 10,229-character offline recipe-organizer brief (publicly linked core brief excludes shared design appendix) (SHA256 c79f4d12dcdbfc3b843a40a068da6c73641e5a484cec4792e9870d2f55fdd935); original experimental Splash DFlash2 environment, requested Low thinking, 64K context and 24,576 completion-token ceiling. No outside feedback, repair, or external network access before grading the first submission. All model-generated files were checked with the same strict browser rubric. Title selector issue tracked separately from functional behavior. Wall time excludes model startup and browser validation.

| Model | Initial wall seconds | Output tokens | Raw strict | Scoped functional |
|---|---:|---:|---|---|
| Muse Glimmer 1.5 | 87.03 | 5,684 | 13/13 | 13/13 |
| Qwen4 Splash | 184.43 | 8,297 | 13/13 | 13/13 |
| Inkling 2 Mini | 832.55 | 10,391 | 4 pass, 1 fail, 8 blocked | 13/13 |
| Mistral 5 Nano | 1330.56 | 22,331 | 13/13 | 13/13 |

Muse completed first-pass generation 2.12x faster than Qwen and 15.29x faster than Mistral; it passed all 13 strict checks without feedback. However, equal functional scores do not show equal aesthetic quality or general usability. Inkling duplicated a test ID; the original strict score is retained. The control-scoped grader restricts only the editable title field selector and changed no app source, so all initial apps additionally demonstrate 13/13 functional checks with that same corrected grader. No uncaught errors/external requests observed in completed checks.

## Separate secondary experiment: externally assisted revisions
The reviewer provided each model with its own browser/layout feedback and source. This tests ability to follow feedback, not autonomous diagnosis, and does not contribute to the primary score or title claims. Prompts differ by model because defects differ.

| Model | Revision wall seconds / output tokens | Strict browser |
|---|---|---:|
| Muse | 57.83 / 6,246 | 13/13 |
| Qwen | 163.01 / 8,938 | 13/13 |
| Mistral | 493.53 / 11,772 | 13/13 |
| Inkling | 640.96 / 10,545 | 13/13 |

Qwen earlier revision interrupted by RAM pressure, excluded from valid artifact timing and retained in logs. All four final apps passed 13/13 strict, but this is not unassisted evidence.

## Visual review: actual desktop and mobile captures
- Qwen Copper Spoon: initial mobile misplaced search icon and first card around y638. Revision first card y261, search icon contained, both actions accessible. Clean, compact, warm type and clear card hierarchy. Editing/deletion are inside the detail flow, rather than inline on initial card.
- Mistral Savor: initial first card near y424; revision near y392, redundant header count removed, subtle editorial typography, compact calm mobile hierarchy and directly visible edit/delete. Strongest restrained design in this review.
- Muse The Hearth Ledger: initial first card near y749; revision near y504, retained prominent editorial hero and colored recipe sections. First recipe now visible on mobile without the original excessive gap; search label readable. Still more vertical space than Qwen/Mistral.
- Inkling Hearth Journal: initial first card near y393 but seed text contained literal escaped newline, ingredient count was displayed as 1. Revision near y394, actual seed ingredients correctly display 7/9/8 with readable two-item previews; unique title input fixed and strict test passes. Clear conventional cards, generous header.

All mobile screenshots are 390px wide; y positions approximate screenshot pixel locations, not an accessibility score. Visual judgments are qualitative, not independent user testing. Mistral's first app was the most refined editorial design in this review; Muse was appealing and functional but initial mobile layout had excessive vertical space. This is a narrow app-building assignment, not full SWE performance. To test autonomous diagnosis, a separate agentic benchmark would need identical access to a browser and test tools, no supplied feedback, and a frozen final-state rubric.

## Reproducibility and limits
This public-facing reference contains the final report, the frozen external case index with upstream links, synthetic tool/retrieval fixtures, the core app brief, grading criteria and aggregate result data. Raw transcripts, generated app source/screenshots, private runtime paths, personal identifiers and operational logs are not included. Only the four-model matched cohort is included in this report. Hosted comparisons are available only as a [separate external reference](references/external-hosted-benchmarks.md). Docker Desktop recovered after the approved restart. Independent grading used the pinned official EvalPlus image, no network, no host mounts, read-only root, unprivileged user and bounded resources. Valid completed coding outputs graded; cutoffs separately tracked. Timing is measured on one Mac/configuration and task set, not a population estimate or guarantee of other hardware. Model parameter count and requested reasoning level are not equivalent compute. No real-account tool writes were performed.
