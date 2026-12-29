# Four-model local AI benchmark: report & test reference

A reproducible **reference pack** for a matched single-device study on an Apple M5 Max with 48 GB unified memory (December 2026). Four open-weight models, one machine, one frozen suite. 1,028 matched task records (257 per model). This repository’s main report covers only that four-model test.

| Model | Original correct / 257 | What stood out |
|---|---:|---|
| Muse Glimmer 1.5 | 246 (95.7%) | Best aggregate; fastest first-pass app; 59/59 tools |
| Mistral 5 Nano | 244 (94.9%) | Reasoning and retrieval accuracy |
| Inkling 2 Mini | 236 (91.8%) | Highest coding correctness; slower, nine cutoffs |
| Qwen 4 | 231 (89.9%) | Fast interactive and paired long-context completion |

**Read**
- [Full findings and limitations](REPORT.md)
- [Scoring rubrics](rubrics/SCORING.md)
- [Sources and provenance](REFERENCE-SOURCES.md)
- [188 upstream task IDs and exact prompt fingerprints](questions/published-task-index.csv)
- [Prompt wrappers](questions/prompt-wrappers.md)
- [59 exact synthetic tool workflows, arguments, responses, final state and expected answers](questions/synthetic-tool-workflows.json)
- [10 exact generated retrieval prompts and answers (compressed)](questions/synthetic-retrieval-cases.json.gz) · [readable index](questions/retrieval-index.json)
- [Recipe app assignment](questions/recipe-app-brief.txt) · [prompt provenance](questions/recipe-app-prompt-note.md)
- [Overall scores](results/overall.csv) · [Coding counts and paired timing](results/evalplus-summary.json) · [covered configurations](results/run-configurations.json)

The [reference code](reference-code/) includes the original synthetic fixture/grading logic and the strict/scoped browser grader adapted only for portable Playwright and browser installation paths. In the observed matched experiment tool output cap was 12,288 tokens per turn, overriding the default in the reference code. This is not a turnkey machine-specific runner; no credentials, private logs, generated apps, screenshots or personal files are distributed. The archive is sufficient to inspect exactly which tests were chosen and how they were evaluated; upstream questions are identified rather than mirrored. [External hosted benchmark context](references/external-hosted-benchmarks.md) is a standalone reference, not included in the local results.

**Use responsibly:** tests include safety-critical simulated operations, not actual account access. Run code grading only in isolation. Model-specific quantization/acceleration and native reasoning settings mean this tests the local configurations, not inherent full-precision quality.
