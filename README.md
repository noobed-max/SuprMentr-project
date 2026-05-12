# QuillStack Demo

A self-contained local demo of the **QuillStack / FanOut-AI** platform — a technical blogging site with:

- 📝 Markdown editor with AI writing assistant (powered by Hermes)
- 🔐 Full auth system — register, login, sessions, profile
- 🔍 Full-text search across posts and hashtags
- ✨ AI chat page with async polling and Stop button
- 💾 Posts & users persisted to JSON (zero external DB needed)

---

## Quick start

```bash
# 1. Create virtualenv & install deps
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 2. Run
python3 app.py
# → open http://localhost:5000
```

Or use the convenience script:

```bash
bash run.sh
```

---

## Configuration (env vars)

| Variable | Default | Description |
|---|---|---|
| `PORT` | `5000` | HTTP port |
| `HERMES_URL` | `http://127.0.0.1:8642/v1` | Hermes AI agent URL |
| `HERMES_API_KEY` | `test123` | API key for Hermes |
| `SESSION_SECRET` | *(dev default)* | Cookie signing secret — **change in production** |
| `POLL_INTERVAL` | `1` | Hermes poll interval in seconds |

---

## Routes

| Route | Auth | Description |
|---|---|---|
| `/` | Public | Post feed |
| `/post/<slug>` | Public | Read a post |
| `/search` | Public | Search posts |
| `/write` | Required | Markdown editor + AI assistant |
| `/ai` | Required | Full AI chat |
| `/register` | — | Create account |
| `/login` | — | Sign in |
| `/logout` | — | Sign out |
| `/profile` | Required | View/edit profile, your posts |

---

## API

| Endpoint | Method | Description |
|---|---|---|
| `/api/generate` | POST | Submit AI prompt → returns `{run_id}` immediately |
| `/api/poll/<run_id>` | GET | Poll generation status |
| `/api/cancel/<run_id>` | POST | Stop generation |
| `/api/posts` | GET/POST | List / create posts |
| `/api/search` | GET | Search (`?q=...&hashtag=...`) |
| `/api/me` | GET | Current user info |
| `/api/health` | GET | Health check |
