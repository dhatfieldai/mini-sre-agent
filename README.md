# Minion SRE Agent

A lightweight GitHub App + AI-powered service that scans a repository for SRE/DevOps best practices, identifies a single critical improvement, and can automatically create a pull request with a suggested fix.

This project is split into two components:

- **ai-engine/** – a FastAPI service that uses the Groq LLM to analyze a repo file and generate a fix.
- **orchestrator/** – an Express server + UI that integrates with a GitHub App, scans a repository, and creates a PR with the AI-generated fix.

---

## 🔧 Quick Start

### 1) Run the AI Engine (Python)

```bash
cd ai-engine
pip install -r requirements.txt
```

Set env vars (example):

```bash
export GROQ_API_KEY="your_groq_api_key"
export PORT=8000
```

Then run:

```bash
python main.py
```

The AI engine exposes:
- `POST /analyze` → returns a JSON with `target_file`, `reason`, `action`
- `POST /get-fix` → returns a JSON with `fixed_code`

### 2) Run the Orchestrator (Node.js)

```bash
cd orchestrator
npm install
```

Set env vars (example):

```bash
export PYTHON_URL="http://localhost:8000"
export GITHUB_APP_ID="<your_app_id>"
export GITHUB_PRIVATE_KEY="<your_pem_contents>"
export PORT=3000
```

Then run:

```bash
npm start
```

### 3) Install the GitHub App

Install the GitHub App associated with this service (your app id) into the repository you want to scan.

### 4) Use the UI

Open `http://localhost:3000` in your browser, connect your GitHub account via the App, enter `owner/repo`, scan, and create a fix PR.

---

## 🧠 How it works

1. The Orchestrator fetches the repo tree via the GitHub API.
2. It calls the AI Engine `/analyze` endpoint with the file list.
3. The AI Engine selects a high-priority file and returns a recommended improvement.
4. If you choose to apply the fix, the Orchestrator fetches the file contents, calls `/get-fix`, and creates a new branch + PR with the updated file.

---

## 📝 Notes

- The AI engine uses Groq (`llama-3.3-70b-versatile`) and expects a valid `GROQ_API_KEY`.
- The GitHub App must have `contents:read` and `contents:write` permissions to create PRs.

---

## 📦 Project Structure

- `ai-engine/` – Python FastAPI service
- `orchestrator/` – Node/Express UI + GitHub App orchestrator

---

## Troubleshooting

- If the Orchestrator fails with `PYTHON_URL not configured`, ensure `PYTHON_URL` is set and points to the running AI engine.
- If GitHub operations fail, confirm `GITHUB_APP_ID` and `GITHUB_PRIVATE_KEY` are correct and your app is installed.
