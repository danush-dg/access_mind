Slide 1 — Title: Access Mind
"Hi everyone. Today we're presenting Access Mind — an autonomous cloud IAM administration system.
The pitch is simple: zero over-provisioning, zero admin bottleneck.
We built this on Gemini 2.5 Flash, FastAPI, and GCP — and we'll show you a live demo shortly."

Slide 2 — IAM Access Is Broken
"Let's start with the problem. Cloud IAM access management is fundamentally broken in most organizations — and it hurts in three ways.

First, it's slow. Engineers file Slack tickets, wait for an admin to respond, and lose days of momentum on work that's blocked behind a permission gate.

Second, it's insecure. Because access requests are painful, admins hand out over-provisioned roles just to avoid the back-and-forth. No expiry. No audit trail. Just broad permissions sitting around waiting to be exploited.

Third, it's entirely manual. Every single request is a human task. Admins become bottlenecks instead of enablers.

The industry average? Over two days to fulfill an access request — and when it finally arrives, it comes with more permissions than anyone actually needed."

Slide 3 — Meet Access Mind
"Access Mind solves this. It's an agentic AI that understands natural language access requests, maps them to the minimum required GCP IAM role, and acts — automatically, safely, and with a full audit trail.

It auto-grants least-privilege roles for routine requests. It escalates high-privilege requests to a human admin queue. It challenges resource terminations with mandatory questions. And it logs every single action, immutably.

The goal: make access instant for engineers and safe for the organization — at the same time."

Slide 4 — Architecture
"Here's how it's built — three clean layers.

At the frontend, a lightweight browser SPA with four views: a chat interface for natural language requests, an admin queue for escalations, a resource manager, and an audit log.

The backend is a FastAPI server with Server-Sent Events for real-time streaming. Every agent thought streams live to the UI as it happens. Gemini 2.5 Flash runs the agentic loop, with guardrails enforced in code before any cloud call is made.

And at the cloud layer, we're talking live GCP — real IAM, real Compute Engine, real Cloud Storage, and the Recommender API for proactive optimization.

These layers talk through our FastMCP server — 12 structured tools over stdio transport that give the agent controlled, auditable access to every GCP operation."

Slide 5 — Security by Design
"Security isn't an afterthought here — it's baked into the architecture.

We have a role guardrail: 16 high-privilege roles — things like roles/owner and roles/iam.admin — are blocked at the code level. The agent never even makes a GCP API call for these. They're denied before the agentic loop can act.

We have a safe-list allowlist: only 20 curated least-privilege roles are eligible for auto-grant. Anything outside that list automatically routes to the human admin queue — no exceptions.

We have termination challenges: before any resource deletion, the agent must ask two mandatory probing questions and receive satisfactory answers. You can't accidentally delete a production VM.

And we have a full audit trail: an append-only NDJSON log. Every action — grants, denials, escalations, deletions — is recorded regardless of outcome. Zero blind spots."

Slide 6 — Demo
"Let's walk through two scenarios.

Scenario one — employee access request. An engineer types: 'I need BigQuery access to run analytics queries.' The agent parses the intent, maps it to roles/bigquery.dataViewer — the minimum required role — and grants it instantly. No ticket. No wait. Done in seconds.

Scenario two — admin resource termination. GCP's Recommender API flags an idle VM: instance-prod-03. Rather than just deleting it, the agent challenges the admin: 'What workloads depend on this instance?' and 'When was it last active?' Only after both questions are answered satisfactorily does the VM get terminated — safely and deliberately.

We'll now show this live."

Slide 7 — Built With
"Quick look at the stack. Gemini 2.5 Flash handles agentic reasoning and native function calling — it's what drives the decision loop. FastAPI with SSE gives us real-time streaming so every agent step is visible live. We're running live GCP — not mocked — real roles, real VMs, real buckets. The FastMCP v3 server gives the agent a structured, safe interface to all 12 cloud operations. Everything is Python on the backend and vanilla JavaScript on the frontend — no framework overhead, no dependencies."

Slide 8 — Why It Matters
"To close on impact — three numbers that tell the story.

Seconds to grant access, versus the industry average of two-plus days. That's engineer time back in engineers' hands.

Zero privilege escalations. Guardrails enforced at the code level mean there are no exceptions, no override paths, no social engineering your way to owner access.

100% of actions audited. Every grant, every denial, every deletion — logged. Compliance teams get full visibility with zero extra work.

And from a deployment standpoint: mock mode for development, Cloud Run for production. No infra overhead. Startup-ready out of the box."

Slide 9 — Closing
"That's Access Mind. Autonomous IAM. Least Privilege. Always.

We'd love to show you the live demo and answer any questions.
Built by Anurag and Danush — powered by Gemini, deployed on GCP Cloud Run.
Thank you."