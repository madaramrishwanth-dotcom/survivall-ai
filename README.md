# RESQ AI – Autonomous Emergency Response & Supply Chain Logistics Swarm

RESQ AI is a full-stack, multi-agent emergency response and humanitarian supply chain logistics platform. It coordinates disaster monitoring, demand analysis, multi-warehouse inventory, route safety verification, fleet allocation, human-in-the-loop approvals, and real-time delivery tracking.

---

## Architecture & Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Recharts, Leaflet + OpenStreetMap
- **Backend:** Python 3.13, FastAPI, REST APIs, WebSockets (`/ws/live`), PBKDF2 + JWT RBAC
- **Database:** PostgreSQL (via `psycopg` & Alembic) with zero-setup local SQLite fallback (`resq_ai.db`)
- **Multi-Agent AI:** LangGraph `StateGraph` orchestrating 7 specialized agents with configurable LLM provider (`mock` | `openai` | `gemini` | `anthropic`)
- **Live external data:** Open-Meteo current/forecast weather and OSRM/OpenStreetMap driving routes; these integrations need internet access and do not provide official warnings or guaranteed live traffic.

### 7 Specialized AI Agents
1. **Weather Monitoring Agent** – Processes official weather warnings, identifies affected zones, cites sources & timestamps.
2. **Emergency Demand Analysis Agent** – Analyzes relief requests, computes transparent priority scores, flags duplicates & conflicts.
3. **Inventory Management Agent** – Monitors warehouse stock, calculates shortages, recommends allocations.
4. **Route Assessment Agent** – Evaluates road-condition reports, flags closures & hazards, labels unverified routes explicitly.
5. **Logistics Coordination Agent** – Matches requests to stock, vehicle capacity, and safe routes without duplicate allocation.
6. **Delivery Tracking Agent** – Monitors transit progress, arrival confirmations, and delayed deliveries.
7. **Central Coordinator Agent** – Synthesizes all 6 agent outputs, resolves conflicts, and creates a consolidated relief plan requiring human administrator approval.

---

## Running Locally on Windows 11 (VS Code)

### 1. Open Project in VS Code
Open the `resq-ai` folder in VS Code (`File -> Open Folder...`).

### 2. Start Backend (Terminal 1 - PowerShell)
```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --port 8000
```
- FastAPI Swagger API docs: `http://127.0.0.1:8000/docs`
- Note: By default `.env` uses `DATABASE_URL=sqlite:///./resq_ai.db` and `LLM_PROVIDER=mock` so it runs immediately without external API keys or a local Postgres server. To use PostgreSQL or an LLM key, update `backend/.env`.

### 3. Start Frontend (Terminal 2 - PowerShell)
*(If PowerShell blocks `npm.ps1`, use `npm.cmd`)*
```powershell
cd frontend
npm.cmd install
npm.cmd run dev
```
- Open `http://localhost:5173` in your browser.

---

## Demo Accounts (Password: `resq1234`)

| Role | Email |
| :--- | :--- |
| **Administrator** | `admin@resq.ai` |
| **Emergency Manager** | `manager@resq.ai` |
| **Warehouse Manager** | `warehouse@resq.ai` |
| **Logistics Operator** | `logistics@resq.ai` |
| **Read-only Viewer** | `viewer@resq.ai` |

---

## End-to-End Walkthrough

1. **Login** as `admin@resq.ai` (`resq1234`) or click the **Administrator** quick-fill button.
2. Click **`SIMULATE FLOOD EMERGENCY`** in the top bar.
3. Watch the **Real-Time AI Agent Activity** panel update as all 7 LangGraph agents collaborate.
4. Open **Interactive Disaster Map** to inspect affected flood zones, warehouses, vehicles, and closed vs. verified open routes.
   The map page also displays current weather at active incidents and can plan a driving route between listed locations. Weather is from Open-Meteo; route distance and ETA are estimates from OSRM and may not reflect live traffic or closures.
5. Open **AI Agent Control Centre**, inspect the Central Coordinator's relief plan, and click **`Approve & Dispatch`**.
6. Open **Delivery Tracking** and **Vehicle Management** (`Advance Simulated Fleet Step`) to monitor dispatches and confirm arrivals.
7. Click **`RESET SIMULATION`** anytime to clear simulated records.

---

## Running Tests

### Backend (`pytest`)
```powershell
cd backend
.\.venv\Scripts\pytest.exe -v
```

### Frontend (`vitest`)
```powershell
cd frontend
npm.cmd test
```

---

## Docker (Optional)
```powershell
docker compose up --build
```
