# OpenClaw – Get it running

Step-by-step to run the FastAPI backend and Vite/React frontend and use Mission Control immediately.

---

## 1. Backend (FastAPI)

**Folder structure (already in place):**

```
backend/
├── dashboard_api/
│   ├── __init__.py
│   ├── app.py       # FastAPI app, CORS, mounts router
│   ├── routes.py    # GET/POST endpoints
│   └── schemas.py   # TaskOut, ReportOut, AlertOut
├── agents/
├── config/
├── scheduler.py
└── main.py
```

**Endpoints:**

- **GET** `/api/tasks`, `/api/reports`, `/api/alerts`, `/api/health`
- **POST** `/api/tasks/{id}/approve`, `/api/tasks/{id}/assign`, `/api/tasks/{id}/status`
- **POST** `/api/alerts/{id}/acknowledge`, `/api/alerts/{id}/resolve`

**Run API only:**

```bash
cd backend
pip install -r requirements.txt
python main.py --api-only
```

API is at **http://localhost:8765**. Use `--host` / `--port` to change.

**Optional security:** In `backend/.env` set `DASHBOARD_SECRET_KEY`. Then POST actions require header `X-API-Key` with the same value.

---

## 2. Frontend (Vite + React)

**Folder structure:**

```
frontend/
├── src/
│   ├── components/   # TaskTable.jsx, AlertsList.jsx, ReportCard.jsx
│   ├── pages/        # MissionControl.jsx
│   └── utils/        # api.js (Axios)
├── index.html
├── package.json
└── vite.config.js
```

**Run:**

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**. The app uses `VITE_API_BASE` (default `"/api"`) so in dev the Vite proxy forwards `/api` to `http://localhost:8765`.

**Optional:** In `frontend/.env` set `VITE_API_KEY` (same as `DASHBOARD_SECRET_KEY`) so POST requests send the key.

---

## 3. How it works

| Layer            | Responsibility |
|-----------------|----------------|
| Python agents   | Run tasks, check sandboxes, write reports/alerts |
| FastAPI backend | JSON API for frontend; approve, assign, resolve |
| React frontend  | Mission Control: tasks, reports, alerts; refresh every 30s |
| Orchestrator    | Coordinates agents; creates tasks for marketing/dev/QA/analytics |

---

## 4. Next steps

1. Run agents so they generate tasks/alerts:  
   `cd backend && python main.py` (no `--api-only`) or run scheduler in another terminal.
2. Start API: `python main.py --api-only`.
3. Start frontend: `cd frontend && npm run dev`.
4. In the dashboard, test **Approve**, **Reject**, **Start**, **Complete** on tasks and **Acknowledge** / **Resolve** on alerts.
