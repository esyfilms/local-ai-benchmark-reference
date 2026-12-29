# Rubric and dataset references

These are primary benchmark publishers or project repositories; study-specific adaptations are disclosed rather than represented as official leaderboard submissions.

| Source | What we took from it |
|---|---|
| [ARC (Allen AI)](https://allenai.org/data/arc) · [dataset](https://huggingface.co/datasets/allenai/ai2_arc) | 35 ARC-Challenge multiple-choice questions, exact IDs in the index |
| [BIG-Bench Hard (Suzgun et al.)](https://github.com/suzgunmirac/BIG-Bench-Hard) | 35 five/seven-object logical deduction questions |
| [GSM8K (OpenAI)](https://github.com/openai/grade-school-math) | 35 arithmetic word problems |
| [MATH-500 (Hugging Face H4)](https://huggingface.co/datasets/HuggingFaceH4/MATH-500) · [source PRM800K](https://github.com/openai/prm800k) | 35 mathematical problems and numeric final-answer rubric |
| [EvalPlus](https://github.com/evalplus/evalplus) · [HumanEval+ v0.1.10](https://github.com/evalplus/humanevalplus_release/releases/tag/v0.1.10) · [MBPP+ v0.2.0](https://github.com/evalplus/mbppplus_release/releases/tag/v0.2.0) | 24 tasks from each; Base + Plus augmented tests; official sanitizer as a separate result |
| [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html) | Inspired strict function names, structured arguments and multi-step native calls |
| [τ-bench paper](https://arxiv.org/abs/2406.12045) · [code](https://github.com/sierra-research/tau-bench) | Inspired scoring final environment state and whether requested actions were actually executed |
| [RULER (NVIDIA)](https://github.com/NVIDIA/RULER) | Inspired synthetic long-context retrieval, multi-hop tracing and aggregation |
| [MLPerf Client Rules](https://github.com/mlcommons/mlperf_client/blob/main/rules/MLPerf_Client_Rules.md) | Inspired latency/throughput measurement and device-specific disclosure |
| [Playwright](https://playwright.dev/docs/test-intro) | Custom browser action verification; NOT an industry-standard app-design score |
| [Speculative decoding (Leviathan et al.)](https://proceedings.mlr.press/v202/leviathan23a.html) · [DFlash](https://proceedings.mlr.press/v306/chen26bv.html) · [Splash releases](https://github.com/incoai/splash/releases) | Runtime and acceleration context, not intrinsic model quality |
| [LiveBench](https://livebench.ai/) · [Artificial Analysis comparison](https://artificialanalysis.ai/models/comparisons/mistral-5-0-nano-vs-claude-opus-5-5) | Separate dated hosted reference scores, not used in the local ranking |

The full third-party task identity and source URL are retained for each selected question. Consult upstream terms before retrieving or redistributing dataset content. No upstream datasets or hidden unit tests are mirrored here. Synthetic cases and the core recipe-app brief are study-specific.
