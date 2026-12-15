# Slice 9: README rewrite (plan Week 5)

> **Status:** Merged 2026-12-13 · **PR:** [#10](https://github.com/gshresta-codes/LLM-eval/pull/10) · **Verification:** FAIL, now fixed

The README now opens with the decision the eval answers, not with setup steps. It follows the structure the plan lays out.

## What changed

- **One-line result** at the top. It is marked pending until the first full run, and no numbers are invented.
- **The question**: can a cheaper model (Llama 3.1 8B), or a stricter prompt, replace Llama 3.3 70B? And can an LLM judge replace manual review?
- **Success criteria table and decision rule**, copied from `criteria.py`, which was committed before any test run.
- **Dataset, systems and ablations**, summarised with links to `DATASET.md`.
- **Results, judge validation and error analysis sections**, each stating which tool fills it in.
- **Limitations**, then step-by-step run commands, the CI table and the project layout. Setup moves to the bottom.
- The run commands give the dev pilot and the main test run different experiment names, because finished result files in an experiment folder are reused. They state the API call counts `--dry-run` reports (about 8,400, or 12,600 with ablations), and show how to create the optional `prices.json`.
- Emoji headers removed.

## Acceptance criteria

| # | Criterion | Check |
|---|---|---|
| 1 | Sections follow the plan's README structure | Read the README |
| 2 | No result numbers appear before a real run | Results, judge and error sections say "Pending" |
| 3 | Every command in the README exists, its flags match the code, and the documented sequence doesn't reuse the pilot's results | Each script's `--help`; the pilot runs as `--name pilot` |
| 4 | Success criteria match `criteria.py` | Compare the two |

Suite on this branch: 146 tests, OK (docs only).

## Still to do (needs a Groq key and your time)

Pilot on the dev set, the full test run (3 runs), 150 blind labels, error tagging, then replace every "Pending" with real numbers and write the resume bullets.


## Verification report: Slice 9

An independent verifier agent checked this branch against the acceptance criteria in its wiki page. It read every named test to confirm the test checks what the criterion claims, ran the suite, and compared the diff with the slice below.

**Verdict:** FAIL, now fixed. Criteria 1, 2 and 4 met. Failed criterion 3: the README's dev pilot and test run both used `--name main`, and finished result files are reused. The verifier reproduced the test run silently mixing in the pilot's 40-item dev files.

**Findings and fixes:**

- Fixed: the pilot runs as `--name pilot`, and the README explains why names must differ.
- The call estimate ignored `--ablations all`. Fixed: about 8,400 calls, or 12,600 with ablations.
- `--prices prices.json` pointed at a file that doesn't exist. Fixed: made optional, with how to create it.
- The wiki Home page used `[[Label|Page]]` links inside a table, which GitHub wikis can break. Fixed: changed to a list.

**Final re-check (after fixes):** 146 tests pass on this branch (`python -m unittest discover -s tests -t .`), the count matches the wiki page, the branch sits on the one below it, and no module has unused imports. That last check stands in for ruff, which could not be installed where this was built; the CI lint job will be the real check.
