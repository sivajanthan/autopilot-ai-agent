# 01 — Product Vision & Requirements

## 1. Executive Vision

Professionals, founders, and operations teams spend hours every day acting as human middleware between their **inbox**, **calendar**, **documents**, **CRM**, and **recurring checklists**. Existing automation tools (Zapier, Make) are brittle rule engines that break on unstructured language, while plain chatbots can draft text but cannot safely execute multi-step workflows across connected systems on a schedule.

**Autopilot AI Agent** bridges this gap: it is a **stateful, approval-governed operations autopilot** that plans and executes cross-app workflows across email, calendar, documents, CRM, and scheduled routines—while giving the user transparent visibility, reversible drafts, and hard policy boundaries.

### Product Principles
1. **Trust Before Autonomy**: Every external write action defaults to Human-in-the-Loop (HITL) approval with a clear diff/preview until the user explicitly grants bounded autonomy.
2. **Cross-Tool Continuity**: Context flows seamlessly across tools (e.g., an incoming email triggers a CRM lookup, checks calendar availability, drafts a reply, and schedules a follow-up task).
3. **Durable & Proactive**: Works both interactively (command center chat) and proactively in the background (cron schedules and real-time webhooks).
4. **Full Auditability**: Every thought-step summary, tool call, approval decision, and external mutation is immutably logged and inspectable.

---

## 2. Target Personas

| Persona | Core Pain Points | Primary Workflows |
| :--- | :--- | :--- |
| **Solo Founder / Executive** | Inbox overload, fragmented meeting prep, forgotten follow-ups | Morning executive brief, inbox triage & reply drafting, pre-meeting dossiers, investor/client follow-up nudges |
| **Operations / Account Manager** | Manual CRM hygiene, scheduling back-and-forth, weekly status reporting | Auto-logging email threads to CRM, flagging stale deals, coordinating multi-party meetings, generating weekly ops digests |
| **Personal Power User** | Juggling personal admin, bills, travel, appointments, and notes | Calendar conflict resolution, daily task planning, document summarization, recurring reminder workflows |

---

## 3. Autonomy & Human-in-the-Loop (HITL) Tiers

Autopilot AI Agent governs every action using four explicit autonomy tiers configurable per workspace, connector, and automation rule:

| Tier | Name | Behavior | Typical Examples |
| :---: | :--- | :--- | :--- |
| **Tier 0** | **Observe & Synthesize** | Read-only access; summarizes, classifies, and answers questions. No external state changes. | Read inbox, check calendar free/busy, search docs, inspect CRM pipeline |
| **Tier 1** | **Draft & Prepare** | Creates non-destructive drafts or internal notes without notifying external parties. | Save Gmail draft, create internal meeting prep doc, suggest CRM field updates |
| **Tier 2** | **Approval-Gated Action** *(Default for writes)* | Pauses execution and creates an **Approval Card** showing exact recipients, payload, and risk score. Executes only after user clicks *Approve* or *Edit & Approve*. | Send external email, send/modify calendar invite, update CRM deal stage, share doc externally |
| **Tier 3** | **Bounded Autonomous Execution** | Executes automatically without manual approval **only** when matching strict user-defined policy rules (allowlisted domains, rate caps, low-risk actions). | Auto-label/archive newsletters, post daily digest to own Slack/email, log meeting notes to internal CRM contact |

---

## 4. Core Operational Workflows (MVP -> V1)

### 4.1 Email Operations Autopilot
- **Smart Triage**: Classify incoming threads (`Urgent`, `Action Required`, `Waiting On`, `FYI`, `Newsletter`) and surface an actionable queue.
- **Contextual Reply Drafting**: Pull relevant prior emails, calendar availability, and CRM notes to generate voice-matched drafts.
- **Follow-Up Watchdog**: Detect unanswered sent emails after $N$ business days and propose polite follow-up drafts.

### 4.2 Calendar & Meeting Autopilot
- **Availability & Scheduling**: Parse scheduling requests from emails, verify buffer times/working hours, and propose optimal slots.
- **Pre-Meeting Briefs**: 30–60 minutes before external meetings, compile attendee roles (from CRM/email history), prior thread summaries, and open action items into a concise brief.
- **Post-Meeting Follow-Through**: Ingest meeting notes/transcripts, extract owners & deadlines, update CRM notes, and draft recap emails.

### 4.3 Document & Knowledge Ops
- **Cross-Doc Synthesis**: Summarize Drive/Notion docs, extract key decisions, and answer workspace questions with source citations.
- **Structured Reporting**: Compile weekly operational reports combining calendar time, inbox highlights, and CRM movement.

### 4.4 CRM Operations
- **Activity Logging**: Summarize relevant client email threads and push structured call/email notes to the matching CRM contact or deal.
- **Pipeline Hygiene**: Identify deals with no activity in $X$ days or missing next steps, and queue outreach drafts in the Approval Inbox.

### 4.5 Scheduled & Event-Driven Automations
- **Cron Routines**: User-defined schedules (e.g., *Weekdays 07:30 local time: Morning Ops Briefing*; *Fridays 16:00: Weekly CRM & Inbox Cleanup*).
- **Event Triggers**: Webhook-driven reactions (e.g., *New VIP email received -> draft response + notify*; *New calendar invite added -> prepare dossier*).

---

## 5. Functional Requirements

| ID | Category | Requirement |
| :--- | :--- | :--- |
| **FR-01** | Auth & Workspaces | Support secure user authentication, workspace isolation, and role-based access (`owner`, `admin`, `member`). |
| **FR-02** | Integration Hub | OAuth2 connect/disconnect flows for Google Workspace (Gmail, Calendar, Drive), Microsoft 365 (phase 2+), Notion, and CRM (HubSpot/Pipedrive) with granular scope visibility. |
| **FR-03** | Command Center UI | Interactive web chat with real-time streaming of agent plans, tool calls, citations, and inline approval cards. |
| **FR-04** | Approval Inbox | Dedicated queue displaying all pending Tier 2 actions with structured previews, inline editing of payloads (e.g., edit email body before sending), Approve/Reject controls, and expiration timeouts. |
| **FR-05** | Automation Builder | Create, enable/disable, test-run (dry-run), and inspect cron-based and webhook-triggered workflows. |
| **FR-06** | Memory & Preferences | Persist explicit user preferences (tone, signature, working hours, VIP contacts) and retrieve relevant semantic context across runs. |
| **FR-07** | Policy & Kill Switch | Workspace policy settings per connector/action plus a single-click **Pause All Autopilots** global kill switch. |
| **FR-08** | Audit Trail | Immutable, searchable timeline of every run, tool invocation, approval decision, and error with trace IDs. |

---

## 6. Non-Functional Requirements (NFRs)

| Category | Target | Design Implication |
| :--- | :--- | :--- |
| **Responsiveness** | First streamed UI token `< 1.5s`; Approval Inbox load `< 300ms` p95 | Async FastAPI + Redis Pub/Sub SSE streaming; indexed PostgreSQL queries |
| **Reliability & Idempotency** | Zero duplicate external side effects (e.g., never double-send an email on retry) | Deterministic idempotency keys persisted before external connector calls |
| **Durability** | Long-running & approval-paused runs survive server restarts | Persistent state-machine checkpoints in PostgreSQL; Redis-backed worker queues |
| **Security & Privacy** | Zero plaintext OAuth tokens in DB or logs; strict tenant isolation | Envelope encryption (AES-256-GCM), workspace-scoped queries, PII redaction in logs |
| **Observability** | 100% of runs traceable end-to-end with token & cost accounting | OpenTelemetry spans across FastAPI, worker runtime, LLM calls, and connectors |
| **Extensibility** | Adding a new connector requires `< 1 day` with no core runtime rewrites | Strongly-typed Connector SDK with declarative tool metadata and risk tags |

---

## 7. Success Metrics (KPIs)

- **Time Saved per Active User**: Target `>= 4 hours/week` on email triage, meeting prep, and CRM hygiene.
- **Draft Acceptance Rate**: `>= 70%` of approval-gated drafts approved as-is or with minor edits.
- **Safety / Zero-Incident Rate**: `0` unauthorized external write actions bypassing policy/HITL gates.
- **Automation Reliability**: `>= 99.0%` scheduled automation completion rate (excluding upstream provider outages).
