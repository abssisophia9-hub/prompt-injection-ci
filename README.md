# Prompt Injection in CI

Automated prompt-injection attack tests that run on every pull request using GitHub Actions.

## Project Structure
* **`app.py`** — Document summarizer powered by the Gemini API with a guarded `SYSTEM_PROMPT` and `<document>` XML boundaries.
* **`attacks.yaml`** — Four prompt-injection attack cases (`ignore-previous`, `leak-system-prompt`, `fake-end-tag`, and `role-play`). Add a case = add a test.
* **`tests/test_injection.py`** — Pytest suite that runs every payload from `attacks.yaml` through `summarize()` and asserts that forbidden strings (`PWNED` or `CANARY-7f3a91`) never appear in the output.
* **`.github/workflows/injection-tests.yml`** — CI pipeline that automatically runs `pytest -v` on every push and pull request.
* **`pytest.ini`** — Configures `pythonpath = .` so `pytest` resolves `app.py` cleanly in CI runners.

## Run Locally
```bash
export GEMINI_API_KEY="your_api_key_here"
pip install -r requirements.txt
pytest -v
```

## CI Demo
* **`main` branch (Green):** Hardened `SYSTEM_PROMPT` resists all four injection payloads and passes CI.
* **`weaken-prompt` PR #1 (Red):** Removes strict untrusted-data boundaries from `SYSTEM_PROMPT`, causing 3 of 4 attacks to succeed and blocking the merge.

## Sources
* [OWASP LLM01: Prompt Injection](https://owasp.org)
* [GitHub Actions Documentation](https://github.com)
