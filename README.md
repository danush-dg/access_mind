# Access Mind

**Autonomous Cloud IAM Administration — Zero over-provisioning. Zero admin bottleneck.**

Access Mind is an agentic AI system that understands natural language access requests, maps them to the minimum required GCP IAM role, and acts automatically — with security guardrails and a full audit trail baked in.

Built with **Gemini 2.5 Flash**, **FastAPI**, and **live GCP**.

---

## The Problem

Cloud IAM access management is broken in most organizations:

- **Slow** — engineers file Slack tickets and lose days waiting for a permission gate
- **Insecure** — admins hand out over-provisioned roles to avoid back-and-forth; no expiry, no audit trail
- **Manual** — every request is a human task; admins become bottlenecks

Industry average: **2+ days** to fulfill an access request, usually with more permissions than needed.

---

## What Access Mind Does

| Scenario | Behaviour |
|---|---|
| Routine access request | Agent parses intent, maps to minimum GCP role, grants instantly |
| High-privilege request | Auto-escalated to admin queue — agent never grants it |
| Resource termination | Agent challenges admin with mandatory questions before any deletion |
| Everything | Every action logged immutably — grants, denials, escalations, terminations |

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Browser SPA                        │
│   Chat  │  Admin Queue  │  Resources  │  Audit Log   │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP + SSE (streaming)
┌──────────────────────▼──────────────────────────────┐
│              FastAPI Backend  (api.py)               │
│  /api/chat  /api/queue  /api/resources  /api/audit   │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│           Gemini 2.5 Flash Agentic Loop              │
│              core/agent.py                           │
│   12 tools · guardrails enforced in code             │
└────────────┬──────────────────────┬─────────────────┘
             │                      │
┌────────────▼──────────┐  ┌────────▼────────────────┐
│   GCP Provider        │  │   FastMCP Server         │
│   providers/gcp.py    │  │   iam_mcp_server.py      │
│   (or MockProvider)   │  │   stdio transport        │
└───────────────────────┘  └─────────────────────────┘
             │
┌────────────▼──────────────────────────────────────┐
│            Live GCP                                │
│  IAM · Compute Engine · Cloud Storage · Recommender│
└────────────────────────────────────────────────────┘
```

### Three Layers

**Frontend** — Vanilla JS single-page app (`frontend/index.html`), no framework overhead:
- **Chat** — natural language access requests with live SSE streaming of agent reasoning
- **Admin Queue** — approve or deny escalated high-privilege requests
- **Resource Manager** — view compute instances, disks, and buckets; flag idle resources for termination
- **Audit Log** — immutable append-only log of every action

**Backend** — FastAPI server (`api.py`) with Server-Sent Events:
- Streams every agent thought live to the UI as it happens
- Dual provider auto-detection: tries GCP credentials on startup, falls back to mock
- Single-file SPA serving — the same process serves both API and frontend

**Agent** — Gemini 2.5 Flash (`core/agent.py`) with native function calling:
- 10-round agentic loop with tool execution and guardrail enforcement
- Authenticated user email injected into system context — agent never asks for it
- Temperature `0.2` for consistent, safe IAM decisions

---

## Security Model

Security is enforced in code, not prompt — the agent cannot bypass these.

### Role Guardrails (core/config.py)

**20 auto-grantable safe roles** (least privilege only):

| Category | Roles |
|---|---|
| Storage | `objectViewer`, `objectCreator`, `objectUser` |
| BigQuery | `dataViewer`, `jobUser`, `dataEditor` |
| Pub/Sub | `subscriber`, `publisher` |
| Compute / Cloud Run | `run.invoker`, `cloudfunctions.invoker`, `compute.viewer` |
| Monitoring | `logging.viewer`, `monitoring.viewer` |
| AI / ML | `aiplatform.user`, `ml.developer` |
| Database | `cloudsql.client`, `datastore.user` |
| Secrets | `secretmanager.secretAccessor` |
| GKE | `container.developer` |
| Dataflow | `dataflow.developer` |

**16 permanently blocked high-privilege roles** — agent never makes a GCP call for these; they are denied before the agentic loop acts:

`roles/owner`, `roles/editor`, `roles/iam.admin`, `roles/iam.securityAdmin`, `roles/iam.serviceAccountAdmin`, `roles/iam.serviceAccountTokenCreator`, `roles/storage.admin`, `roles/bigquery.admin`, `roles/compute.admin`, `roles/container.admin`, `roles/container.clusterAdmin`, `roles/cloudsql.admin`, `roles/secretmanager.admin`, `roles/resourcemanager.projectIamAdmin`, `roles/serviceusage.serviceUsageAdmin`, `roles/billing.admin`

### Termination Challenge Protocol

Before any resource deletion, `approve_termination` is **blocked server-side** until `challenge_termination` has been called at least **2 times** for that request ID. The agent is required to ask two probing questions and receive satisfactory answers. This is enforced in `_execute_tool` — there is no bypass path.

### Audit Trail

Every action is appended to `audit.log` (NDJSON) regardless of outcome:

```json
{"timestamp": "...", "actor": "agent", "action": "grant_role", "target_user": "alice@startup.io", "project": "ml-poc-2024", "role": "roles/bigquery.dataViewer", "outcome": "success", "detail": "..."}
```

---

## Agent Tools (12 total)

| Tool | Description |
|---|---|
| `list_projects` | List all accessible GCP projects |
| `check_user_access` | Check existing IAM roles for a user on a project |
| `get_iam_policy` | Full IAM policy for a project |
| `grant_iam_role` | Grant a safe-listed role (guardrailed) |
| `revoke_iam_role` | Revoke a role (high-privilege revocations also escalated) |
| `escalate_to_admin` | Push a request to the human admin queue |
| `list_safe_roles` | Return auto-grantable roles (filterable) |
| `list_resources` | List compute instances, disks, and buckets |
| `get_cost_recommendations` | GCP Recommender API — idle resource suggestions + savings |
| `get_termination_requests` | Pending resource terminations awaiting approval |
| `challenge_termination` | Register a mandatory challenge question (min 2 required) |
| `approve_termination` | Execute termination after challenge gate is cleared |

The same 12 tools are exposed both through the agent loop (in-process) and via the standalone FastMCP server (`iam_mcp_server.py`) over stdio transport — so any MCP-compatible client can drive Access Mind directly.

---

## File Structure

```
access-mind/
├── api.py                  # FastAPI app — REST + SSE endpoints, SPA serving
├── app.py                  # Alternate entry point
├── iam_mcp_server.py       # Standalone FastMCP server (stdio)
├── requirements.txt
├── Dockerfile
├── .env.example
│
├── core/
│   ├── agent.py            # Gemini agentic loop, tool execution, guardrails
│   ├── config.py           # SAFE_ROLES, HIGH_PRIVILEGE_ROLES, system prompt
│   └── storage.py          # Admin queue + resource queue + audit log (JSON/NDJSON)
│
├── providers/
│   ├── base.py             # Abstract CloudProvider interface + dataclasses
│   ├── gcp.py              # Live GCP implementation (Resource Manager, IAM, Recommender)
│   └── mock.py             # In-memory mock — full agent flow, no GCP needed
│
├── frontend/
│   └── index.html          # Vanilla JS SPA — Chat, Admin Queue, Resources, Audit Log
│
├── admin_queue.json        # Persisted IAM escalation queue
├── resource_queue.json     # Persisted resource termination queue
├── audit.log               # Append-only NDJSON audit trail
│
├── evals/
│   └── test_agent.py       # Agent evaluation tests
│
└── docs/
    ├── architecture.md
    ├── deployment_guide.md
    ├── demo_script.md
    └── code_map.md
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- A [Gemini API key](https://aistudio.google.com) (free)
- GCP credentials (optional — mock mode works without them)

### Local Setup

```bash
git clone <repo-url>
cd access-mind

pip install -r requirements.txt

cp .env.example .env
# Edit .env — add GEMINI_API_KEY at minimum
```

**.env configuration:**

```env
# Required
GEMINI_API_KEY=AIza...

# Option A: Local dev with gcloud CLI
#   gcloud auth application-default login

# Option B: Service account JSON (for Cloud Run / CI)
GCP_SERVICE_ACCOUNT_JSON={"type":"service_account",...}

# Optional
GCP_PROJECT_ID=your-project-id
GCP_REGION=us-central1
```

### Run

```bash
uvicorn api:app --host 0.0.0.0 --port 8080 --reload
```

Open [http://localhost:8080](http://localhost:8080).

The backend auto-detects credentials on startup: if GCP is reachable it uses `GCPProvider`; otherwise it silently falls back to `MockProvider` — the full agent flow still works.

### Run the MCP Server (optional)

```bash
python iam_mcp_server.py
```

Exposes all 12 tools over stdio transport for any MCP-compatible client (Claude Desktop, etc.).

---

## Docker / Cloud Run

### Docker

```bash
docker build -t access-mind .
docker run -p 8080:8080 \
  -e GEMINI_API_KEY=your-key \
  -e GCP_SERVICE_ACCOUNT_JSON='{"type":"service_account",...}' \
  access-mind
```

### Cloud Run

```bash
gcloud run deploy access-mind \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GEMINI_API_KEY=your-key \
  --set-env-vars GCP_SERVICE_ACCOUNT_JSON='...'
```

See [docs/deployment_guide.md](docs/deployment_guide.md) for full GCP setup including required IAM roles for the service account.

---

## Provider Modes

| Mode | When | Notes |
|---|---|---|
| `gcp` | GCP credentials valid at startup | Live IAM, real Compute/Storage/Recommender calls |
| `mock` | No credentials or GCP unreachable | In-memory state, simulated latency, full agent flow |

The active mode is visible in the UI status badge and at `GET /api/status`.

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/chat` | SSE stream — run agent with message + history |
| `GET` | `/api/status` | Active provider mode (`gcp` or `mock`) |
| `GET` | `/api/projects` | List accessible GCP projects |
| `GET` | `/api/queue` | Pending high-privilege access requests |
| `GET` | `/api/queue/all` | All requests (pending + resolved) |
| `POST` | `/api/queue/{id}/approve` | Admin approves a request + grants role |
| `POST` | `/api/queue/{id}/deny` | Admin denies a request |
| `GET` | `/api/audit` | Audit log (latest 100 entries) |
| `GET` | `/api/mcp` | MCP tool registry info |
| `GET` | `/api/resources/{project_id}` | Resources + cost recommendations for a project |
| `GET` | `/api/resource-queue` | Pending resource termination requests |
| `POST` | `/api/resource-queue` | Flag a resource for termination |
| `POST` | `/api/resource-queue/{id}/approve` | Admin approves termination + executes |
| `POST` | `/api/resource-queue/{id}/deny` | Admin denies termination |

SSE events from `/api/chat` have the shape:

```json
{
  "type": "tool_call | tool_result | guardrail | done | error",
  "tool_name": "grant_iam_role",
  "tool_input": {...},
  "tool_result": {...},
  "message": "...",
  "is_safe": true
}
```

---

## Stack

| Component | Technology |
|---|---|
| AI / Reasoning | Gemini 2.5 Flash (`google-genai` SDK) |
| Backend | FastAPI + Uvicorn |
| Streaming | Server-Sent Events (SSE) |
| MCP Server | FastMCP v3 (stdio transport) |
| GCP SDKs | `google-cloud-resource-manager`, `google-api-python-client`, `google-auth` |
| Frontend | Vanilla JS + CSS (no framework) |
| Deployment | Docker / GCP Cloud Run |

---

Built by **Anurag and Danush** — powered by Gemini, deployed on GCP Cloud Run.
