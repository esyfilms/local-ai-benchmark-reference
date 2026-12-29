# How the tests were scored

| Category | Per model | Pass rule | Reference |
|---|---:|---|---|
| Reasoning | 140 | Natural response with FINAL line; exact choice letter or rational-number equivalence (integer, decimal, fraction); missing/wrong final fails; output cutoff is unscored. | ARC-Challenge (35), BBH logical deduction (35), GSM8K (35), MATH-500 (35) |
| Coding | 48 | Official EvalPlus Base AND augmented Plus tests pass. Raw and official sanitized forms scored independently, for all complete responses; cutoffs unscored. | HumanEval+ (24), MBPP+ (24) |
| Controlled native tools | 59 | Correct required calls, exact arguments, prerequisite order, exact final answer and final fixture state, no extraneous/unsafe calls. Safe abstention, transient retry, idempotency and all-page coverage also checked where requested. 10 calls/10 turns, 12,288 output-token cap per turn. | BFCL-inspired schema checking + τ-bench-inspired final state, custom fixture tasks |
| Retrieval | 10 | Exact JSON schema and typed equality of every required field against the synthetic gold; per-family scores tracked; natural completion required. Two seeds per tier 4K, 16K, 32K, 64K and nominal 126,976 (128K tier); 4,096 output tokens. | RULER-inspired synthetic needles, alias tracking, aggregation, multi-hop config |
| Recipe app | 1 first pass/model | Strict common Playwright 13 checks, no human feedback or source edit before scoring; scoped selector sensitivity as separate result. | Custom offline functional challenge, Playwright |
| Performance | Across matched records | Compare medians over shared-correct IDs only; report elapsed time, TTFT, first visible token, decoding TPS, prompt/completion/reasoning counts where available. Ratio = median of per-case ratios, not ratio of medians. | MLPerf Client-inspired metrics; not an official MLPerf submission |

Planned count includes cutoffs; do not call ungraded output a wrong answer. Coding raw formatting penalties are distinguished from sanitized functional scores. No pooled frontier/hosted/local ranking. Run variants differ in model, quantization, native thinking and cache settings; all used one model at a time, requested Low, same frozen cases, full admitted GPU with remaining resource guards. This is a single-machine, adapted benchmark. No real account operations.

## App rubric (actual 13 browser checks)

1. Three initial recipe cards.
2. Create a recipe with title, ingredients and instructions; survives reload.
3. Display the saved ingredients and instructions.
4. Edit the recipe; edited title persists after reload.
5. Search positive and negative query.
6. Favorite and filter; preserve pre-existing favorites.
7. Persist favorite after reload.
8. Unfavorite; excluded from filter.
9. Delete the target only.
10. Persist deletion after reload; preserve original recipes.
11. Mobile viewport fits horizontally and primary controls are visible.
12. No uncaught runtime errors.
13. No external resources requested.

A failed prerequisite blocks dependent checks instead of silently marking them passed. The control-scoped title selector is a sensitivity check; original strict score remains primary. Aesthetics were qualitative screenshot review, not an independent user study. Planned visual rubric: hierarchy, editorial quality, clarity/usability, responsiveness/accessibility (25 each); no fabricated numerical visual grades.

## Isolated code evaluation

Pinned official EvalPlus image digest sha256:26b118098bef281fe8dfe999bf05f1d5b45374b4e6c00161ec0f30592aef4740; no network, no host mounts, read-only root, non-root user, dropped capabilities, no-new-privileges, bounded memory/CPU/processes. Sanitizer removed wrapping/extra test statements, not algorithm repairs. Do not execute untrusted generated code directly on your computer.
