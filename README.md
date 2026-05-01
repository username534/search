# OpenClaw – Zolaid AI Agent System

Multi-agent orchestration for Zolaid: sandbox monitoring, marketing, development support, and analytics, coordinated through **Jarvis** and a **Mission Control** dashboard.

## Structure

```
zolaid-openclaw/
├── backend/                 # Python logic and API
│   ├── agents/              # Orchestrator & specialist agents
│   ├── config/              # YAML and env.example
│   ├── alerts/              # Slack/email alerts
│   ├── shared/              # Models and store
│   ├── dashboard_api/       # FastAPI endpoints for dashboard
│   ├── docs/                # DECISIONS.md (Dev agent)
│   ├── scheduler.py
│   └── main.py
├── frontend/                # React (Vite) Mission Control UI
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── utils/
│   ├── public/
│   └── package.json
├── docs/
└── requirements.txt
```

## Setup

### Backend

1. From repo root:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   pip install -r requirements.txt
   ```
2. Copy `backend/config/env.example` to `backend/.env` (or root `.env`) and set `ZOLAID_WEBSITE_URL`, `ZOLAID_API_BASE`, optional `SLACK_WEBHOOK_URL`.
3. Run from **backend** directory so imports resolve:
   ```bash
   cd backend
   python main.py
   ```
   - **API only**: `python main.py --api-only` → http://localhost:8765
   - **Scheduler only**: `python main.py --scheduler-only`
   - **Both** (default): API + scheduler

### Frontend

1. From repo root:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
2. Open **http://localhost:5173**. The Vite dev server proxies `/api` to the backend (port 8765). Start the backend API so the dashboard has data.

## Components

| Component | Role |
|-----------|------|
| **Jarvis** | Orchestrator: assigns tasks, prevents conflicts, collects reports, sends critical alerts |
| **Marketing Agent** | Monitors website; suggestions and campaigns (queued for approval) |
| **Dev Agent** | API health; maintains `backend/docs/DECISIONS.md` |
| **QA Sandbox Agent** | Tests Browser, Image, Video, AI sandboxes every 15 min |
| **Analytics Agent** | KPIs; alerts Marketing/Dev on drops |
| **Mission Control** | React UI: reports, tasks, alerts; approve, assign, resolve |

## Security & approval

- **IP ownership**: All logic and data stay under Zolaid.
- **User data**: Private; no export/schema change without approval.
- **No permanent changes** without human approval unless in `security.auto_approve_safe`.

## Optional

- **Subdomain monitoring**: `backend/config/config.yaml` → `subdomain_monitoring`.
- **Slack**: Set `SLACK_WEBHOOK_URL` in `.env`.
- **Email**: Extend `backend/alerts/delivery.py`.
