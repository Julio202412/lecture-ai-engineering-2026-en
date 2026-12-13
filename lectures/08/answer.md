# Lecture 08 answers

## Exercise

<!-- Leave incomplete steps blank. -->

- STEP 1–3 decisions (pass / fail):
  - STEP 1 (`91f0b8d` baseline): fail (`pass_rate: 0.67`, 1/3 failed on `lec02-lora` due to missing citation format)
  - STEP 2 (`no-citations`): fail (`pass_rate: 0.67`, exit code `1`; gate stopped the change)
  - STEP 3 (`restored`): pass (`pass_rate: 1.00`, `citation_rate: 1.00`, all 3 regression cases passed)
- Why STEP 2 failed, based on the runs and traces:
  - Stage 0 unit tests still passed (`30 passed`) and `search_materials` continued to execute without errors (`search_error_rate: 0.00`, 2–3 model responses per question), showing that tool retrieval worked properly.
  - However, in Stage 1 (`lec02-lora`), the model referenced the source in prose (`"According to Lecture 02 (slide 52): ..."`) without using the required citation format, causing `Citation ✗` and `Expected lecture ✗` (`pass_rate: 0.67`, `citation_rate: 0.67`), so the regression gate rejected the run.
- Notes or questions:
  - Note: During the initial STEP 2 command (`no-citations`), `instructions` remained `28311a20723b` (`Changed since baseline: none`) because `app/agent.py` had not yet been modified, so the failure reflected the model's stochastic citation-formatting miss on `lec02-lora` (which also occurred in the initial baseline run before passing consistently on `restored`).

## Homework

<!-- Complete one level. -->

- Level (Basic / Implementation / Advanced): Basic
- What you did:
  - Evaluated the backup/fallback model `gemini-3.1-flash-lite` against the primary model `gemini-3.5-flash-lite` (`restored`) on the Lecture 08 regression suite (`data/eval/lec08_regression.jsonl` v1, 3 cases) with 3 repeats using:
    `AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name backup-model`
  - Compared run parameters, aggregate metrics (`pass_rate`, `citation_rate`, `search_error_rate`, `requests_per_question`, latency), and per-case failure modes in MLflow (`lec08-gate`).
- Results:
  - **Primary (`gemini-3.5-flash-lite`, `restored`):** `pass_rate = 1.00` (3/3), `citation_rate = 1.00`, `search_error_rate = 0.00`, `requests_per_question = 2.33`, latency mean `2.1 s` (median `1.9 s`, max `2.9 s`) → **Gate decision: Pass**.
  - **Backup (`gemini-3.1-flash-lite`, `backup-model`, 3 repeats / 9 total trials):** `pass_rate = 0.44 ± 0.19` (4/9 passed), `citation_rate = 0.44 ± 0.19`, `search_error_rate = 0.00`, `requests_per_question = 2.00`, latency mean `4.8 s` (median `2.8 s`, max `13.7 s`) → **Gate decision: Fail** (5 regression cases failed; gate stopped the change).
  - **Failure mode & Go/No-Go decision:** **No-Go** for switching directly to `gemini-3.1-flash-lite`. Although `search_error_rate` remained `0.00` (tool calls succeeded), the backup model frequently wrote informal prose attributions (e.g., `"According to Lecture 02..."`) instead of the required citation tag format (`Citation ✗`, `Expected lecture ✗`), dropping `pass_rate` from `1.00` to `0.44 ± 0.19` and more than doubling mean latency (`4.8 s` vs. `2.1 s`, with tail latency up to `13.7 s`).
- Notes or questions:
  - Transient API load/rate-limit retries (`503` / `429`, retrying after 30 s) occurred during Stage 1 calls and contributed to higher wall-clock execution time, while per-case model response latency on `gemini-3.1-flash-lite` also spiked up to `13.7 s` on `lec02-lora` (Round 2).
