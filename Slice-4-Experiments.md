# Slice 4: Systems, baselines and the experiment runner (plan Week 4)

> **Status:** Merged 2026-12-12 · **PR:** [#5](https://github.com/gshresta-codes/LLM-eval/pull/5) · **Verification:** PASS

Turns "one model scored once" into a ranked spread of systems, from a floor near 0% up to the strongest model, all on the same items with the same judge, repeated for stability.

## What changed

- **`systems.py`** registers the plan's 8 systems:
  - `floor-idk`
  - `shuffled`
  - `llama8b-minimal`
  - `gptoss20b`
  - `llama70b-default` (the reference)
  - `gptoss120b`
  - `llama70b-cautious`
  - `llama8b-cautious-fewshot`
- **Ablations:**
  - temperature 0.7
  - max tokens 128
  - no system prompt
  - judge swap, which re-scores the reference's cached answers, so with the cache on it makes no new generation calls
- **Baselines.**
  - The floor always answers "I don't know".
  - The shuffled baseline gives each item another item's reference-system answer, with no item keeping its own.
- **`run_experiments.py`.**
  - Writes one result file per system and run, plus `manifest.json`.
  - `--runs 3` checks stability.
  - Finished files are skipped on re-run, so you can resume after hitting Groq's daily limit. `--force` redoes them.
  - `--dry-run` prints the plan and an API-call estimate without calling anything.
- The runner gains `--few-shot` (two worked examples from `prompts.py`) and a fixed-answer hook used by the baselines.
- Every result row now carries `checks` (conciseness, refusal, format rules) next to the judge score.
- **`criteria.py`** holds the success bars and decision rule. Commit them **before** the first test-set run.
- **`summarize.py runs/<exp>`** reports:
  - systems ranked with 95% CIs and run-to-run spread
  - a system × slice table
  - a judge threshold sweep (3/4/5)
  - latency (p50/p95), tokens, and cost per 1k queries (with `--prices prices.json`)
  - a paired McNemar test and bootstrap difference for the candidate vs the reference
  - a met / not-met table for every success criterion, plus the decision rule
  - all of it also saved to `summary.json`.

## Acceptance criteria

| # | Criterion | Verified by |
|---|---|---|
| 1 | Registry matches the plan's 8 systems and model ids | `test_eight_systems_from_plan` |
| 2 | Shuffled baseline is a derangement: no item keeps its own answer | `test_shuffled_is_derangement` |
| 3 | Floor passes only unanswerable items | `test_full_spread_runs_and_baselines_behave` |
| 4 | Every system × run gets a result file + manifest; shuffled runs after its source | same, `test_run_order_puts_source_first` |
| 5 | Resume skips finished files; `--force` redoes them | `test_resume_skips_existing` |
| 6 | Ablation overrides reach the API (temperature, max tokens, no system prompt) | `test_ablation_overrides` |
| 7 | Dry run estimates calls and makes none | `test_dry_run_estimates_without_calls` |
| 8 | Summary: pass rates, slice table, confident-wrong rate, paired test, criteria verdict | `TestSummarize` |

Suite on this branch: 121 tests, OK.

## Before a real run

- Check Groq's model list. The gpt-oss models may change or be deprecated.
- Fill `prices.json` from Groq's pricing page so the cost criterion can be judged.
- Estimated cost (`--dry-run`): the 200-item test set × 8 systems × 3 runs is 3,600 answer calls (the floor and shuffled baselines make none) plus 4,800 judge calls. Adding `--ablations all` brings it to about 12,600. Spread that over a few days.


## Verification report: Slice 4

An independent verifier agent checked this branch against the acceptance criteria in its wiki page. It read every named test to confirm the test checks what the criterion claims, ran the suite, and compared the diff with the slice below.

**Verdict:** PASS. 8/8 criteria met.

**Findings and fixes:**

- The wiki page referred to a later slice and gave a wrong API call estimate. Fixed: the estimate is now 3,600 answer + 4,800 judge calls for the test set × 8 systems × 3 runs (about 12,600 with ablations), matching `--dry-run`.
- The judge-threshold sweep disappeared if any row was an error row. Fixed.
- `unittest.main()` sat above `TestSummarize`. Fixed: moved to the end of the file.

**Final re-check (after fixes):** 121 tests pass on this branch (`python -m unittest discover -s tests -t .`), the count matches the wiki page, the branch sits on the one below it, and no module has unused imports. That last check stands in for ruff, which could not be installed where this was built; the CI lint job will be the real check.
