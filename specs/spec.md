# Support Ticket Triage – Spec

Tech-stack agnostic. Source: Q1 Candidate Brief v3.

## 1. Context
Staff submit an IT problem (short description + screenshot). Today a support agent reads each ticket from scratch. This system triages tickets automatically so the agent starts the day with a prepared, prioritised queue. It must run with no AI model, API key, account or internet access.

## 2. Goals / Non-goals
**Goals:** live queue; background triage; deterministic rule-based priority; evidence verified against source; never guess on bad input; human override with audit trail; crash-safe; swappable reader; API; one-command start; Azure IaC (not deployed).

**Non-goals:** duplicate-ticket detection, accounts beyond basic login, SLA timers, email integration, multi-tenancy.

## 3. Architecture (logical components)
Frontend · Backend API · Durable store · Worker · Reader (pluggable) · Azure IaC

**Flow:** submit → API validates, persists ticket + image, enqueues job, returns immediately (`queued`) → worker claims job → reader → classify → verify evidence → priority → gate → save result, emit event → queue page updates live → agent reviews.

## 4. Ticket lifecycle
`queued → processing → triaged | needs_review → resolved_by_agent (accepted | changed)`

- `processing` jobs carry a lease/heartbeat; expired leases return to `queued` (crash recovery).
- Failed after N retries → `needs_review` with reason `processing_failed`.

## 5. Frontend

### 5.1 Submit page
- Fields: description (required, length-limited); screenshot (required, image types only, size limit).
- Client-side validation and clear errors; on success show ticket ID and link to queue.
- Never blocks on triage; shows `queued` immediately.

### 5.2 Queue page
- Columns: ID, submitted time, description snippet, status, category, priority, needs-review flag.
- Updates live (push, with polling fallback); no manual refresh.
- Sort/filter by priority and status; needs-review first by default.
- Stays responsive with 20+ simultaneous tickets.

### 5.3 Agent view (ticket detail)
- Screenshot beside the suggestion panel.
- Suggestion: category, priority, confidence, evidence list (source: `description` | `screenshot_text`), and the priority rule that fired.
- `needs_review`: show reasons (unreadable, low confidence, contradictory, failed) and **no pre-filled category**.
- Actions: accept, or change category/priority with optional note. Change history shown.

### 5.4 Basic login
- Simple login gating queue and agent view; single "agent" role.

### 5.5 UX / accessibility
- Loading, empty and error states; keyboard accessible; image zoom on agent view.

## 6. Backend

### 6.1 API (HTTP, JSON, versioned)

| Method | Path | Purpose |
|---|---|---|
| POST | `/tickets` | Create ticket (multipart: description, image). Returns 202 + id |
| GET | `/tickets` | List; filters: status, category, priority, needs_review; pagination |
| GET | `/tickets/{id}` | Ticket + triage result + evidence + audit history |
| GET | `/tickets/{id}/screenshot` | Original image |
| POST | `/tickets/{id}/review` | Agent accept/change `{action, category?, priority?, note?}` |
| GET | `/events` | Live stream of ticket updates (SSE / WebSocket / poll equivalent) |
| POST | `/auth/login` | Basic login |
| GET | `/health` | Liveness / readiness |

Triage result: `{category|null, priority|null, confidence, status, needs_review_reasons[], evidence[{text, source, verified}], priority_rule, reader_name, reader_version}`

Errors: consistent `{error:{code,message}}`; 4xx for validation (bad type, too large, empty); 5xx never leaks internals.

### 6.2 Functions / modules

| Module | Responsibility |
|---|---|
| IntakeService | Validate input, store image (content-checked, renamed, size-capped), create ticket and enqueue job in one transaction. |
| JobQueue (durable) | `enqueue`, `claim` (atomic, with lease), `heartbeat`, `complete`, `fail(retry)`, `reclaim_expired`. |
| Worker loop | Claim → run pipeline → persist → emit event. Configurable concurrency; idempotent per ticket. |
| Reader interface | `read(image_bytes) → {text, confidence, meta}`; implementation chosen by config. Options: OCR-library reader, rules/simulated reader, optional AI reader (off by default). |
| Classifier | Keyword/regex rule table per category with weights; scores description and screenshot text; returns ranked candidates and matched snippets. |
| EvidenceVerifier | Each evidence snippet must literally appear (case/whitespace normalised) in description or screenshot text; otherwise discarded and counted. |
| PriorityEngine | Explicit rule table (category base priority + escalation keywords such as "all users", "outage", "cannot work"). Returns priority and rule id. Pure function. |
| TriageGate | Sets `needs_review` with category = null when: reader confidence below threshold; text empty or too short; top score below minimum; tie between top categories; description and screenshot disagree; no verified evidence remains; worker failure. |
| ReviewService | Apply agent decision; write immutable audit record `{ticket, who, when, before, after, note}`. |
| EventBus | Publish ticket-changed events to the live channel. |
| AuthService | Basic credential check and session/token. |

### 6.3 Data model

| Entity | Fields |
|---|---|
| Ticket | id, description, image_ref, status, created_at, updated_at |
| TriageResult | ticket_id, category?, priority?, confidence, reasons[], reader_name/version, rules_version, created_at |
| Evidence | id, ticket_id, text, source, verified |
| Job | id, ticket_id, state, attempts, lease_expires_at, last_error |
| AuditEntry | id, ticket_id, actor, action, before, after, note, at |
| User | id, username, password hash |

### 6.4 Reliability, performance, security, config
- Persist before ack; jobs survive worker crash; leases and capped retries.
- Submit path independent of triage latency; 20 concurrent submissions must not freeze the UI.
- Idempotent processing (re-run never duplicates evidence or audit).
- Structured logs with ticket id; health endpoint.
- Security: upload type sniffing and size cap, no path traversal, hashed passwords, no secrets in repo. Synthetic sample data only, no PII.
- Config (env/file): reader selection, confidence thresholds, retry/lease durations, concurrency, upload limits, optional AI reader toggle (default off).

## 7. Reader (swappable component)
- Single interface, selected by config; system fully functional with offline readers.
- Contract tests run against every reader implementation.
- Low-quality or rotated images yield low confidence → `needs_review`, never a guess.

## 8. Infrastructure (Azure, as code, not deployed)
- Define: web hosting for frontend + API, worker compute, managed database, blob storage for screenshots, optional queue service, secrets store, logging/monitoring, network and identity basics.
- Short rationale: cost, simplicity, independent worker scaling, queue durability, secrets handling.
- Validate/lint locally; no deployment.

## 9. Delivery
- One command starts API, worker, frontend and store from a clean checkout.
- Seed script and samples; README (start command, what was built).
- Short note: approach, decisions, omissions and why, next-week plan, AI-tool usage.
- Git repository with full history.

## 10. Testing & verification
- **Unit:** classifier, evidence verifier, priority rules, gate.
- **Integration:** submit → triaged; review and audit recorded.
- **Resilience:** kill worker mid-job → resumes after restart, nothing lost.
- **Load:** 20 tickets at once → UI/API stay responsive, all processed.
- **Inputs:** 5 provided samples plus custom awkward cases (blank, huge, wrong file type, rotated/blurry, text vs screenshot contradiction, missing description).
- **Reader swap:** change config → system still works.

## 11. Open questions
- Login model for submitters vs agents?
- Retention of screenshots and audit data?
- Confidence thresholds (tune on samples).
