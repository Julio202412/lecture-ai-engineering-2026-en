# Lecture 9 Exercise and Homework: Run open-quri and Compare a One-Part Change to the System Prompt

## Goals for This Session

In this session, you will complete the four improvement stages covered in Lecture 9: collect and classify answers, form a hypothesis about the cause, decide on one minimal change, and compare results before and after the change. By the end, you should be able to:

- Start open-quri on your local computer or in Codespaces and confirm that it returns answers
- Read terminal traces and inspect the chunks used to produce an answer
- Change exactly one part of the system prompt
- Ask the same question again and compare the answers before and after the change

open-quri is a public repository based on Quri, the course's question-answering chatbot ([matsuolab/open-quri](https://github.com/matsuolab/open-quri)). This exercise runs open-quri on your local computer or in GitHub Codespaces. If you can set up the environment locally, local execution is more convenient for the exercise and homework. The exercise is not submitted. Only the homework is submitted, as in previous sessions, by writing `lectures/09/answer.md` in a fork of this course repository and creating a PR.

You may choose OpenAI or Gemini as the answer-generation model. Quri (quri.omnicamp.us) uses an OpenAI model. Use OpenAI if you are willing to pay for API usage. To stay within the free tier, use the Gemini API key registered in Lecture 1.

## What to Use in Lecture 9

Run open-quri for the exercise; submit this course repository's `answer.md` for the homework.

| Item | Location | Purpose |
|---|---|---|
| open-quri | Your local computer or your own fork's Codespace | Answering agent and interface |
| Course-material index | `apps/demo-api/data/index.sqlite` in open-quri | Search target; extracted from the distributed ZIP |
| Traces | `pnpm dev` terminal and `apps/demo-api/data/traces.jsonl` in open-quri | Records searches, chunks, evidence, and answers for each question |
| System prompt | `_ANSWER_RULES` in `packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py` in open-quri | Text that controls answer formatting; changed in STEP 3 |
| Submission file | [lectures/09/answer.md](answer.md) in this course repository | Records homework results |

The course-material index is derived from the AIE-2026 course in Quri (quri.omnicamp.us) and contains the Japanese materials from Lectures 1–8 and shared course documents. The source materials themselves are not included in the open-quri repository. The index ZIP is available only to enrolled students at:

- [Google Drive: course index](https://drive.google.com/drive/folders/1kOOZ3clEJuBNbzxcH8nkg7p2XpcSaYO)

| ZIP | When to use it |
|---|---|
| `aie-index-openai.zip` | When using an OpenAI API key; uses the same kind of model as Quri and incurs API costs |
| `aie-index-gemini.zip` | When using a Gemini API key; uses the key from Lecture 1 and can stay within the free tier |

## Exercise (40 minutes)

Complete preparation through STEP 4 in approximately 38 minutes.

### Preparation: Set Up open-quri (about 5 minutes)

Choose whether to run open-quri locally (Preparation A) or in Codespaces (Preparation B). Preparation A is recommended for anyone who can set up the environment locally. It avoids stopping and restarting Codespaces and makes it easier to use the same environment for the homework.

#### Preparation A: Run Locally

It is best to complete this before class so that the exercise time can begin with STEP 1. The procedure has been verified on macOS. On Windows, run the same steps inside WSL.

1. Install or verify the following tools:
   - Node.js 24 (`node -v` should show `v24`)
   - pnpm 10 (enable it with Corepack: `corepack enable`)
   - [uv](https://docs.astral.sh/uv/getting-started/installation/) 0.12.10 or later (`uv --version`; Python 3.13 is provisioned automatically by uv)
2. Clone open-quri and install dependencies:

```bash
git clone https://github.com/matsuolab/open-quri.git
cd open-quri
pnpm install --frozen-lockfile --filter 'learning-app...'
uv sync --frozen --package quri-demo-api
```

3. Copy the example environment file:

```bash
cp apps/demo-api/.env.example apps/demo-api/.env
```

4. Open `apps/demo-api/.env` in an editor and configure the model you will use. This file is excluded from commits.
   - OpenAI: Enter the OpenAI API key after `OPENAI_API_KEY=`. Confirm that `ANSWER_AGENT_MODEL_NAME` is `gpt-5.6-luna`; change it if necessary.
   - Gemini: Replace the first three lines, from `LLM_PROVIDER=openai` through `ANSWER_AGENT_MODEL_NAME=`, with the following three lines. Replace `...` with the Gemini API key issued in Lecture 1.

```text
LLM_PROVIDER=gemini
GEMINI_API_KEY=...
ANSWER_AGENT_MODEL_NAME=gemini-3.5-flash-lite
```

5. Download the appropriate ZIP from Google Drive and extract it into `apps/demo-api/`. The example below uses OpenAI. For Gemini, use `aie-index-gemini.zip`. Adjust the ZIP path to match the download location.

```bash
unzip ~/Downloads/aie-index-openai.zip -d apps/demo-api
```

When `apps/demo-api/data/index.sqlite` exists, preparation is complete. Continue with STEP 1.

#### Preparation B: Run in Codespaces

Codespace creation takes several minutes. Start it while the instructions are being explained.

1. Open [matsuolab/open-quri](https://github.com/matsuolab/open-quri) and click **Fork** in the upper-right to fork it into your account.
2. In GitHub **Settings → Codespaces → Secrets**, register the API key. In **Repository access**, select the open-quri fork you just created. Never write key values into source code or commits.
   - OpenAI: Create a secret named `OPENAI_API_KEY` containing the OpenAI API key and a secret named `ANSWER_AGENT_MODEL_NAME` with the value `gpt-5.6-luna`.
   - Gemini: Edit `GEMINI_API_KEY` registered in Lecture 1, add the fork under **Repository access**, and save.
3. On the open-quri fork page, select **Code → Codespaces → Create codespace on main**. A browser-based VS Code window will open, and dependency installation will begin. Wait until the terminal returns to a prompt.
4. When using Gemini, create `apps/demo-api/.env` in the Explorer and save the following two lines. The file is excluded from commits. This step is not needed for OpenAI.

```text
LLM_PROVIDER=gemini
ANSWER_AGENT_MODEL_NAME=gemini-3.5-flash-lite
```

5. Download the appropriate ZIP from Google Drive and drag it into `apps/demo-api/` in the Explorer. Run the following commands to extract it. The example below uses OpenAI. For Gemini, use `aie-index-gemini.zip`.

```bash
cd apps/demo-api && unzip aie-index-openai.zip && cd ../..
```

When `apps/demo-api/data/index.sqlite` exists, preparation is complete.

- If you register a secret after creating the Codespace, stop and restart the Codespace: open **Codespaces** in the lower-left, choose **Stop Current Codespace**, then reopen it from the fork page.
- If Gemini is used without creating `.env`, `LLM_PROVIDER` remains `openai`, the application looks for an OpenAI key, and it starts in mock mode.
- If the ZIP provider and `LLM_PROVIDER` do not match, startup stops with an embedding-model mismatch error.

### STEP 1: Start open-quri and Send One Question (about 10 minutes)

Goal: Send a question through the interface and receive an answer.

1. In a terminal, run `pnpm dev`. Startup is successful if the terminal reports that demo-api and learning-app are running, for example on `http://localhost:8001`, with `LLM_PROVIDER=openai` (or `LLM_PROVIDER=gemini`).
2. Open the interface in a browser. Use http://localhost:5173 for a local installation. In Codespaces, open port 5173 from the **Ports** tab (it may open automatically).
3. Ask one question about the course materials and confirm that an answer is returned.
4. Read the trace from `--- trace ---` through `--- end trace ---` in the `pnpm dev` terminal.

The principal trace fields are:

| Line | Information |
|---|---|
| `[question]` | The submitted question |
| `[tool call]` | The search call and the words passed as `query` |
| `[tool return]` | Chunk count and, for each result, ID, source name, search type, score, and a text excerpt |
| `[answer basis]` | Whether the model classified the answer as grounded, etc., how many chunks it used as evidence, and why any candidate IDs were rejected |
| `[citations]` | Materials displayed as citations in the interface |
| `[answer]` | Answer length, elapsed seconds, and token count |
| `[versions]` | Model name and system-prompt hash (`prompt=`) |

The same information is also stored as one JSON line per question in `apps/demo-api/data/traces.jsonl`.

### STEP 2: Send Three Questions and Write a Short Note (about 9 minutes)

Goal: Add a circle, triangle, or cross and a short note to each of three questions.

1. Create three questions whose answers can be verified by opening the course materials.
2. Send them one at a time and read the answers. Label each answer with `○`, `△`, or `×`.
3. Inspect the trace. Check whether the chunks needed for the answer were retrieved and whether any IDs were rejected in the evidence record.
4. Briefly note where you think the likely cause lies.

Example questions with different perspectives:

| Perspective | Example |
|---|---|
| Procedure or command | What command should I use to recreate a practice branch? |
| Across sessions | What is the difference between the exercises in Lectures 3 and 5? |
| Numbers or deadlines | When is the homework deadline? |
| Conditional | Under what circumstances is the homework considered complete? |

- It is fine if all answers receive `○`. In that case, explain in terms of the chunks why the answers were good.
- Procedure and command questions are useful for STEP 3.

### STEP 3: Change One Part of the System Prompt and Resend the Same Question (about 10 minutes)

Goal: Keep both the before and after versions of the answer to the same question.

1. Open the following open-quri file in your editor. `_ANSWER_RULES` is the system prompt that controls answer formatting. In Codespaces, open another terminal alongside `pnpm dev`, run `code` with this path, and press Enter.

```text
packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py
```

2. In the line after `"If only partial or indirect evidence exists in the materials, hedge your answer "`, the next line currently ends with `"and separate the material-grounded part from the general-knowledge supplement.\n"`. Add the following sentence on one line, adding one ASCII space between `supplement.` and `\n"`. Do not move it outside the surrounding quotation marks. Save the file; demo-api will restart automatically.

```text
Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.
```

3. Create a new thread in the interface and resend exactly one question from STEP 2. Choose a question for which you noted that ungrounded information was mixed into the answer. If no such question exists, choose a procedure or command question.
4. Compare the answer before and after the change. Confirm that `prompt=` in `[versions]` in the trace also changed.

- A new thread prevents the previous conversation from influencing the answer.
- It is also valid if the answer does not change or becomes overly labeled or difficult to read. Record the result as-is.

### STEP 4: Stop open-quri (about 4 minutes)

Goal: Keep the exercise results locally and stop open-quri (and the Codespace if used).

1. Record the submitted questions and judgments, short notes, before-and-after answers from STEP 3, and `prompt=` from the traces in a local note. These records can be copied directly into the homework `answer.md`.
2. If you changed a file in STEP 3, restore the file and save it.
3. Press **Ctrl+C** in the `pnpm dev` terminal to stop it. In Codespaces, also open **Codespaces** in the lower-left and choose **Stop Current Codespace**.

The exercise is not submitted. Any STEP left unfinished may be completed during homework time.

### Troubleshooting

If a problem cannot be resolved, report the symptom and exact displayed message in chat.

| Symptom | Remedy |
|---|---|
| Codespace creation does not finish | Reload the page. If it still does not finish, recreate it |
| App starts in mock mode locally | Check `LLM_PROVIDER`, the key (`OPENAI_API_KEY` or `GEMINI_API_KEY`), `ANSWER_AGENT_MODEL_NAME`, and `apps/demo-api/data/index.sqlite`. If `uv --version` is older than 0.12.10, run `uv self update` |
| App starts in mock mode in Codespaces | Confirm that the open-quri fork is included in the secret's Repository access and, for Gemini, check `apps/demo-api/.env` and the index location. After changing a secret, stop and reopen the Codespace |
| Startup reports an embedding-model mismatch | The ZIP and `LLM_PROVIDER` do not match. Use `aie-index-gemini.zip` for Gemini and `aie-index-openai.zip` for OpenAI |
| Port 5173 is unavailable | Verify that `pnpm dev` is running and check the forwarded port in the Codespaces **Ports** tab |
| `pnpm install` reports a Node.js version mismatch | Confirm `node -v` shows `v24`. If using nvm, run `nvm use` in the open-quri directory (`.nvmrc` specifies 24) |
| API error 429 or 503 | 429 means a rate limit, such as Gemini's free tier; 503 means the service is busy. Wait one minute and retry. If 503 continues, wait longer |
| No answer is returned after STEP 3 | Inspect the terminal error. Confirm whether the added sentence is inside the quotation marks, correct it, and save |
| Changing the system prompt does not change the answer | Inspect `prompt=` in the trace. If it did not change, confirm that the file was saved |
| No trace appears in the terminal | Check whether `.env` contains `QURI_TRACE=0`, then restart |

## Homework (Complete One Level)

Choose one of three levels: Basic, Implementation, or Advanced. Completing any one level is enough.

| Level | Work |
|---|---|
| Basic | Create at least 10 evaluation questions, judge their answers with `○`, `△`, or `×`, classify failures, and count them |
| Implementation | Perform the Basic task with at least 20 questions, choose one classification to address, read and summarize its cases, and write a hypothesis. Make one change and compare before and after on two cases |
| Advanced | Preserve quality while making the answers faster or cheaper. Perform the Basic task with at least 20 questions, make one change, and compare elapsed seconds or token counts across all questions without increasing `×` |

It saves time to continue in the same environment after the exercise. When using the same open-quri instance and model as the exercise, the three STEP 2 questions and their short notes may count toward the homework question total. The STEP 3 change and before/after comparison may also be used as the one change for Implementation or Advanced.

With Gemini's free tier, submit roughly two questions per minute. You may distribute work across days because the daily limit resets each day. If a question produces an error and leaves no trace, send it again.

### Basic Procedure

The Basic level stops after collecting answers and classifying them, without making a change.

1. Create at least 10 evaluation questions. Open the materials yourself and choose questions whose answers you can verify.
2. Send each question and judge it with `○`, `△`, or `×`.
3. Read the traces and write a short note. In Quri (quri.omnicamp.us), traces are unavailable, so write what can be inferred from the answer and citation sources.
4. Summarize the notes into classifications and count the cases in each classification.

- Basic work may be performed in Quri (quri.omnicamp.us). To continue with Implementation or Advanced, start with open-quri. Results from environments with different models, indexes, or system prompts cannot be used as before/after comparisons.
- More questions make it easier to compare counts across classifications.

### Implementation Procedure

Implementation means forming a hypothesis and making one change before comparing results.

1. Run at least 20 questions in open-quri for the Basic task. Review the counts and severity, then choose one classification to address.
2. Read every case in that classification and write a hypothesis identifying where in the pipeline the problem occurs (search, returned chunks, answer generation, and so on) and the evidence supporting the hypothesis.
3. Make exactly one change consistent with the hypothesis (system prompt, search settings, or another area). The STEP 3 change from the exercise is also valid.
4. Resend one case from the selected classification and one case that received `○` after the change, then compare before and after.

- The `○` case is included to check whether the change causes answers to other questions to degrade.

### Advanced Procedure

Advanced aims to make answers faster or cheaper while preserving quality. Use open-quri.

1. Run at least 20 questions in open-quri for the Basic task and collect the before-change judgments and traces.
2. Change exactly one of the following: switch to a cheaper model, reduce the number of chunks returned by search, or shorten the system prompt.
3. Resend all questions after the change and compare the `○`/`△`/`×` counts and trace elapsed time or token counts (input and output).
4. Report whether elapsed time or token count decreased without increasing `×`. If it decreased but `×` increased, record that result too.

You can sum elapsed time and tokens from `apps/demo-api/data/traces.jsonl` using `jq`:

```bash
jq -s '{"questions": length, "elapsed_s": (map(.elapsed_s) | add), "input_tokens": (map(.usage.input_tokens) | add), "output_tokens": (map(.usage.output_tokens) | add)}' apps/demo-api/data/traces.jsonl
```

- To count before and after separately, copy `traces.jsonl` to a different name before the change, then clear it before resending the questions.
- As with Implementation, change only one item. Changing the model and chunk count together makes it impossible to determine which change caused the result.

### Homework Submission

1. In your fork of this course repository, click **Sync fork → Update branch**, then open a Codespace as in previous sessions. In the terminal, run:

```bash
git switch main
git pull --no-rebase
git switch -c lec09
```

2. In `lectures/09/answer.md`, record the environment and model you used, the questions and judgments, failure classifications and counts, and, for Implementation or Advanced, the before/after comparison. In the final **Homework** section, record the level attempted, hypotheses for Implementation or Advanced, results, and observations or questions.
3. Commit and push, then create a PR from `lec09` to `main` in your fork. Confirm that the base repository is your fork.

```bash
git add -A
git commit -m "Lecture 9 homework"
git push -u origin lec09
```

- If `git switch main` stops because changes remain on a previous-session branch, commit those changes and retry.
- If `a branch named 'lec09' already exists`, switch to it with `git switch lec09`.

The default deadline is one week after the lecture date. AI tools may be used, but submit work that you have personally verified and understood.

## References

- open-quri: https://github.com/matsuolab/open-quri
- Husain & Shankar (2026), Evals FAQ (error-analysis methodology): https://hamel.dev/blog/posts/evals-faq/
- OpenAI API keys: https://platform.openai.com/api-keys
- Gemini API rate limits: https://ai.google.dev/gemini-api/docs/rate-limits
- GitHub Codespaces secrets: https://docs.github.com/en/codespaces/managing-your-codespaces/managing-your-account-specific-secrets-for-github-codespaces
