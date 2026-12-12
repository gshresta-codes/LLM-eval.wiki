# Slice 0: Foundation

> **Status:** Merged 2026-12-12 · **PR:** [#1](https://github.com/gshresta-codes/LLM-eval/pull/1) · **Verification:** PASS

Makes the project installable, testable offline and clean to clone. Every later slice builds on it.

## What changed

- `llm_client.py`: the Groq client is created on first use instead of at import, so modules import without the SDK or an API key.
- `requirements.txt` (`groq`) and `requirements-dev.txt` (adds `pytest`, `ruff`); `ruff.toml`.
- `.gitignore`; the committed `__pycache__/` folder is removed.
- `tests/fakes.py`: `FakeGroq`, a stand-in for `client.chat.completions.create` that records calls and returns scripted replies.
- Tests are `unittest.TestCase` classes, so they run with `pytest` in CI and with plain `python -m unittest` where pytest is not installed.

## Acceptance criteria

| # | Criterion | Verified by |
|---|---|---|
| 1 | All modules import with no `GROQ_API_KEY` and no network | `test_modules_import_without_api_key` |
| 2 | No bytecode tracked; `__pycache__/` ignored | `test_no_bytecode_tracked`, `git ls-files` |
| 3 | Dataset filters by tag and id still work | `TestLoadDataset.test_filters` |
| 4 | Test suite runs offline | `python -m unittest discover -s tests -t .`: 3 tests, OK |

## How to run

```bash
pip install -r requirements-dev.txt
python -m pytest            # or: python -m unittest discover -s tests -t .
```


## Verification report: Slice 0

An independent verifier agent checked this branch against the acceptance criteria in its wiki page. It read every named test to confirm the test checks what the criterion claims, ran the suite, and compared the diff with the slice below.

**Verdict:** PASS. 4/4 criteria met.

**Findings and fixes:**

- `test_no_bytecode_tracked` only read `.gitignore`. Fixed: it now also checks `git ls-files` for tracked `.pyc` / `__pycache__`.

**Final re-check (after fixes):** 3 tests pass on this branch (`python -m unittest discover -s tests -t .`), the count matches the wiki page, the branch sits on the one below it, and no module has unused imports. That last check stands in for ruff, which could not be installed where this was built; the CI lint job will be the real check.
