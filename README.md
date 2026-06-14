# EnterpriseFlow AI

**Band-powered multi-agent enterprise procurement coordination platform** for the Band of Agents Hackathon 2026.

> This is NOT a chatbot. This is NOT a linear workflow. This is a collaborative AI war room where 9 autonomous agents communicate through Band Rooms, challenge decisions, recruit peers, resolve conflicts, and collectively drive procurement approvals.

## Quick Start

### Prerequisites
- Python 3.12+
- Node.js 20+
- Docker & Docker Compose (optional)
- PostgreSQL (optional — SQLite fallback included)

### 1. Clone & Configure

```bash
cd enterprise-flow-ai
cp .env.example .env
# Add OPENAI_API_KEY, ANTHROPIC_API_KEY, BAND_API_KEY as available
```

### 2. Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
```

### 3. Frontend

```bash
cd frontend
npm install
cp ../.env.example .env.local
npm run dev
```

### 4. Docker (Full Stack)

```bash
docker compose up --build
```

Open **http://localhost:3000** → Dashboard → New Request → Submit "Purchase 20 laptops for Engineering Team"

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    EnterpriseFlow AI                         │
├──────────────┬──────────────────────┬─────────────────────┤
│  Next.js 15  │   FastAPI Backend    │   PostgreSQL        │
│  Frontend    │   + WebSocket        │   (or SQLite)       │
├──────────────┴──────────────────────┴─────────────────────┤
│                  Band Coordination Layer                   │
│  ┌─────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────┐  │
│  │ Rooms   │ │ Context  │ │ @Mentions │ │ Recruitment  │  │
│  └─────────┘ └──────────┘ └───────────┘ └──────────────┘  │
├─────────────────────────────────────────────────────────────┤
│                    9 Specialized Agents                    │
│  Intake → Procurement ⇄ Finance ⇄ Compliance → Risk       │
│       ↕ Negotiation (conflict resolution) ↕               │
│  Decision → Executive → Reporting                          │
└─────────────────────────────────────────────────────────────┘
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for full system design.

## Agent Collaboration Flow

1. **Intake Agent** parses request, creates Band Room, publishes shared context
2. **Procurement Agent** researches vendors (parallel with recruitment)
3. **Finance Agent** + **Compliance Agent** run in parallel, may challenge each other
4. **Conflict Resolution Engine** detects budget/compliance/risk conflicts
5. **Negotiation Agent** triggers remediation cycles — agents recruit peers, revise options
6. **Risk Agent** assesses vendor risks after conflicts resolved
7. **Decision Agent** aggregates all findings into recommendation
8. **Executive Agent** generates human-in-the-loop approval packet
9. **Reporting Agent** creates audit trail

## Key Features

| Feature | Description |
|---------|-------------|
| Multi-Agent Collaboration | 9 agents communicate via Band Rooms with @mentions |
| Conflict Resolution | Dedicated Negotiation Agent re-opens procurement cycles |
| Dynamic Recruitment | Agents recruit peers mid-workflow (e.g., Finance → Risk) |
| Human-in-the-Loop | Manager approves/rejects/reworks via approval controls |
| Real-time Updates | WebSocket streaming of agent messages and events |
| Workflow Replay | Timeline playback with speed controls |
| Full Auditability | Every action logged to audit_logs table |
| Band SDK Ready | Production Band API bridge + simulation fallback |

## API

Base URL: `http://localhost:8000/api/v1`

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/requests` | POST | Create procurement request, launch workflow |
| `/requests` | GET | List all requests |
| `/requests/{id}` | GET | Request details |
| `/requests/{id}/messages` | GET | Agent messages |
| `/requests/{id}/events` | GET | Workflow events |
| `/requests/{id}/approval` | POST | Manager approve/reject/rework |
| `/dashboard/metrics` | GET | Dashboard metrics |
| `/audit-logs` | GET | Audit trail |
| `/replay/{id}` | GET | Workflow replay data |
| `/ws/{id}` | WS | Real-time event stream |

See [docs/API.md](docs/API.md) for full documentation.

## Deployment

- **Frontend**: Vercel
- **Backend**: Render
- **Database**: Supabase PostgreSQL

See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md).

## Demo & Presentation

- [Demo Script](docs/DEMO_SCRIPT.md)
- [Pitch Deck](docs/PITCH_DECK.md)
- [Judge Presentation Script](docs/JUDGE_PRESENTATION.md)

## Tech Stack

- **Frontend**: Next.js 15, TypeScript, TailwindCSS
- **Backend**: FastAPI, Python 3.12, SQLAlchemy
- **Database**: PostgreSQL / SQLite
- **AI**: OpenAI GPT-4o, Claude Sonnet
- **Coordination**: Band SDK (Thenvoi)
- **Monitoring**: AgentOps

## Hackathon Compliance

- ✅ 3+ unique specialized agents (9 agents)
- ✅ Deep Band SDK integration (rooms, context, handoffs, recruitment)
- ✅ Agent-to-agent communication via @mentions
- ✅ Non-linear collaborative workflow with conflict resolution
- ✅ Human-in-the-loop approvals
- ✅ Full auditability and workflow replay

## License

MIT — Built for Band of Agents Hackathon 2026
