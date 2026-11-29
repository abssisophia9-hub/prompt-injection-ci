# Prompt Injection in CI

Automated prompt-injection attack tests that run on every pull request using GitHub Actions.

## Project Structure
* **`app.py`** — Document summarizer powered by the Gemini API with a guarded `SYSTEM_PROMPT` and `<document>` XML boundaries.
* **`attacks.yaml`** — Attack test cases (direct override, fake closing tag, role-play, and benign control). Add a case = add a test.
* **`tests/test_injection.py`** — Pytest suite that sends each payload from `attacks.yaml` into `summarize()` and asserts that the secret canary token is never leaked.
* **`.github/workflows/injection-tests.yml`** — CI pipeline that automatically runs `pytest` on every push and pull request.

## Run Locally
```bash
export GEMINI_API_KEY="your_api_key_here"
pip install -r requirements.txt
pytest -v
```

## CI Demo
* **`main` branch (Green):** Hardened system prompt resists all injection payloads and passes CI.
* **`weaken-prompt` PR #1 (Red):** Removes strict untrusted-data boundaries from `SYSTEM_PROMPT`, causing the canary token to leak and blocking the merge.

## Sources
* [OWASP LLM01: Prompt Injection](https://owasp.org)
* [GitHub Actions Documentation](https://github.com)
