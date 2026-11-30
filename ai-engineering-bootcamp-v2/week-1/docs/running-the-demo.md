# Running the Week 1 `/ask` demo

A practical guide to setting up, running and testing the five stages, with commands for Windows (Git Bash and PowerShell) and Mac. Run everything from the `week-1` folder.

## What the project does

`/ask` is a small FastAPI endpoint. You POST a question, it forwards it to an OpenAI model and returns the answer. The project builds it in five stages, each a standalone app:

| Stage | File | Adds |
|-------|------|------|
| 1 | `serve_stage1.py` | Plain string answer + `tokens_used` |
| 2 | `serve_stage2.py` | Structured output (Pydantic): `answer`, `confidence`, `sources_needed` |
| 3 | `serve_stage3.py` | Validation guardrail + retry (`force_bad` demo option) |
| 4 | `serve_stage4.py` | Per-request `model` override + `latency_ms` |
| 5 | `serve_stage5.py` / `main.py` | Everything above + `cost_usd` |

## 1. One-time setup

You need an OpenAI API key (https://platform.openai.com/api-keys).

### Windows, Git Bash

```bash
cd /c/Projects/AI-Internship-Fork/ai-engineering-bootcamp-v2/week-1
python -m venv .venv
source .venv/Scripts/activate      # Windows uses Scripts, not bin
pip install -r requirements.txt
cp .env.example .env
```

If `python` isn't found, try `py -m venv .venv`.

### Windows, PowerShell

```powershell
cd C:\Projects\AI-Internship-Fork\ai-engineering-bootcamp-v2\week-1
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
```

If PowerShell blocks `Activate.ps1`, run this once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

### Mac

```bash
cd ai-engineering-bootcamp-v2/week-1
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

### Add your API key

Edit `.env` (not `.env.example`) and set the key with no quotes or spaces around the `=`:

```
OPENAI_API_KEY=sk-your-real-key
```

`.env` is git-ignored. Never put a real key in `.env.example`, because that file is tracked.

The venv is created once. In later sessions, only activate it again. When it's active, the prompt starts with `(.venv)`. Type `deactivate` to leave it.

## 2. Run a stage

Pick one stage at a time:

```bash
uvicorn serve_stage1:app --host 127.0.0.1 --port 8000 --reload
```

Swap `serve_stage1` for `serve_stage2` to `serve_stage5`. `main:app` is the full system, the same as stage 5. Stop the server with Ctrl+C.

Only one server can use a port at a time. To switch stages, stop the current server first, or give each its own `--port`.

## 3. Ask a question

`/ask` accepts **POST** only. Opening it in a browser or running `curl localhost:8000/ask` sends a GET and returns `405 Method Not Allowed`.

### Git Bash / Mac

```bash
curl -s -X POST http://127.0.0.1:8000/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is RAG in one sentence?"}'
```

Add `"model": "gpt-4o-mini"` to the body for stages 4 and 5.

### PowerShell

`curl` is an alias for `Invoke-WebRequest` in PowerShell. Use `Invoke-RestMethod`:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/ask `
  -ContentType "application/json" `
  -Body '{"question": "What is RAG in one sentence?"}'
```

Or use real curl with escaped quotes:

```powershell
curl.exe -s -X POST http://127.0.0.1:8000/ask -H "Content-Type: application/json" -d "{\"question\": \"What is RAG in one sentence?\"}"
```

### Why the quotes differ in the curl command

`-H "Content-Type: application/json"` is plain text, so either quote style works. `-d '{"question": "..."}'` is JSON, which needs double quotes around keys and strings. Single quotes around the whole body stop the shell from touching the inner double quotes. This applies to POSIX shells (Git Bash, Mac), not PowerShell.

### No curl needed

FastAPI generates an interactive page at http://127.0.0.1:8000/docs. Fill in the question and click **Execute**.

## 4. Streamlit UI

Open a second terminal, activate the venv, and run:

```bash
streamlit run demo_page.py
```

It opens http://localhost:8501. In the page:

1. Set **API base URL** to `http://127.0.0.1:8000` (match the port you used).
2. Select the stage that matches the server you started.
3. Type a question and submit.

The UI only talks to the server that is running. If the selected stage and the running server don't match, you'll see the wrong fields or errors.

## 5. Reading a stage 5 response

| Field | Meaning |
|---|---|
| `answer.answer` | The model's text reply |
| `answer.confidence` | The model's self-reported certainty (not a measured accuracy) |
| `answer.sources_needed` | Whether the model thinks the answer needs sources |
| `tokens_used` | Total tokens, prompt plus reply |
| `model` | The model that answered (default `gpt-4o`) |
| `latency_ms` | Time the request took, in milliseconds |
| `cost_usd` | Estimated cost of the request |

Things to try: send `"model": "gpt-4o-mini"` and compare cost and speed, run stage 1 to see the plain-string shape, or send `"force_bad": true` on stage 3 to watch the retry.

## 6. Smoke test all stages

```bash
python test_all_stages.py        # python3 on Mac
```

With the venv activated, the script starts each stage on its own free port, so it won't clash with a server on 8000. It sends 7 real `POST /ask` requests, all with the question `"What is Retrieval-Augmented Generation in one sentence?"`, and prints PASS/FAIL per stage. These are billed OpenAI calls, a few cents in total.

| Stage | Requests | Body |
|---|---|---|
| 1 | 1 | `{"question": ...}` |
| 2 | 1 | `{"question": ...}` |
| 3 | 2 | `{"question": ...}`, then `{"question": ..., "force_bad": true}` |
| 4 | 1 | `{"question": ..., "model": "gpt-4o-mini"}` |
| 5 | 2 | `{"question": ..., "model": "gpt-4o-mini"}`, then `{"question": ..., "model": "gpt-4o"}` |

The script picks the uvicorn path by OS (`.venv\Scripts\uvicorn.exe` on Windows, `.venv/bin/uvicorn` elsewhere). It hides the servers' output, so a failure shows only "server did not start".

## Troubleshooting

**`WinError 10013` when starting uvicorn.** Windows refused to bind the port. Either another program is using it or Windows reserved it.

- Quick fix: use another port, for example `--port 8080`, and update the UI's API base URL.
- Find the owner (Git Bash): `netstat -ano | grep :8000`. In PowerShell: `Get-NetTCPConnection -LocalPort 8000`, then `Get-Process -Id <PID>`.
- Check reserved ranges: `netsh interface ipv4 show excludedportrange protocol=tcp`. Pick a port outside every listed range.
- Check what the process is before killing it. It may be another project's server.

**`OpenAIError: Missing credentials`.** `OPENAI_API_KEY` isn't set. Put the real key in `.env`, save it, and restart the server.

**`405 Method Not Allowed` or no output from curl.** You sent a GET. Use POST with a JSON body (section 3).

**pip "new release available" notice.** Harmless. Ignore it or run `python -m pip install --upgrade pip`.
