# Gradio + FastAPI LLM Chat

Simple chat demo:

- `frontend.py` — Gradio UI
- `backend.py` — FastAPI `/chat` API that calls OpenAI
- `main.py` — separate FastAPI `/analyze` example (not used by the Gradio UI)

The Gradio app sends each message to `http://127.0.0.1:8000/chat`. Start the backend before the frontend.

## Setup

Open PowerShell in this folder.

Create and activate the virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks the activate script:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Install packages:

```powershell
python -m pip install -r requirements.txt
```

Copy the sample env file and add your own key locally:

```powershell
Copy-Item .env.sample .env
```

Then edit `.env` and set `OPENAI_API_KEY`. Do not commit `.env`. `.env.sample` stays in the repo with an empty value.

## Start the servers

Use two terminals. Activate `.venv` in both.

Backend:

```powershell
cd d:\study\agent\llm-lab\gradio-fast-api
.\.venv\Scripts\Activate.ps1
python -m uvicorn backend:app --host 127.0.0.1 --port 8000
```

Frontend:

```powershell
cd d:\study\agent\llm-lab\gradio-fast-api
.\.venv\Scripts\Activate.ps1
python frontend.py
```

Open:

- Gradio UI: http://127.0.0.1:7860
- FastAPI docs: http://127.0.0.1:8000/docs

Optional analyze API:

```powershell
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Do not run `main.py` and `backend.py` on port 8000 at the same time.

## Stop the servers

In each server terminal, press `Ctrl+C`.

Or stop whatever is listening on the backend and frontend ports:

```powershell
Get-NetTCPConnection -LocalPort 8000,7860 -State Listen -ErrorAction SilentlyContinue |
  Select-Object -ExpandProperty OwningProcess -Unique |
  ForEach-Object { Stop-Process -Id $_ -Force }
```

## Restart the servers

1. Stop both servers with the command above, or `Ctrl+C` in each terminal.
2. Start the backend again.
3. Start the frontend again.

Backend restart:

```powershell
python -m uvicorn backend:app --host 127.0.0.1 --port 8000
```

Frontend restart:

```powershell
python frontend.py
```

If a port is still busy after stop, run the stop command again, then start the servers.
