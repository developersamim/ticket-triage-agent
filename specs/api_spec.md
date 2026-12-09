# Support Ticket Triage – API Spec

Part of [spec.md](spec.md). Related: [serverless_spec.md](serverless_spec.md) · [frontend_spec.md](frontend_spec.md) · [infra_spec.md](infra_spec.md)

## 1. Scope
The synchronous backend: intake, queries, agent review, login, live updates and health. It also owns the shared data model and ticket lifecycle. Background triage is in [serverless_spec.md](serverless_spec.md).

**Non-goals:** duplicate-ticket detection, accounts beyond basic login, SLA timers, email integration, multi-tenancy.

## 2. Ticket lifecycle
`queued → processing → triaged | needs_review → resolved_by_agent (accepted | changed)`

| Transition | Owner |
|---|---|
| create → `queued` | API |
| `queued` → `processing` → `triaged` / `needs_review` | Background processing |
| `triaged` / `needs_review` → `resolved_by_agent` | API (review) |

## 3. Endpoints
HTTP, JSON, versioned.

| Method | Path | Purpose |
|---|---|---|
| POST | `/tickets` | Create ticket (multipart: description, image). Returns 202 + id |
| GET | `/tickets` | List; filters: status, category, priority, needs_review; pagination |
| GET | `/tickets/{id}` | Ticket + triage result + evidence + audit history |
| GET | `/tickets/{id}/screenshot` | Original image |
| POST | `/tickets/{id}/review` | Agent accept/change `{action, category?, priority?, note?}` |
| GET | `/events` | Live stream of ticket updates (push or poll equivalent) |
| POST | `/auth/login` | Basic login |
| GET | `/health` | Liveness / readiness |

### 3.1 Triage result shape
```
{
  category | null,
  priority | null,
  confidence,
  status,
  needs_review_reasons[],
  evidence[ { text, source, verified } ],
  priority_rule,
  reader_name,
  reader_version
}
```
`source` is `description` or `screenshot_text`.

### 3.2 Errors
- Consistent shape: `{ error: { code, message } }`.
- 4xx for validation failures (bad type, too large, empty).
- 5xx never leaks internals.

## 4. Modules

| Module | Responsibility |
|---|---|
| IntakeService | Validate input; store image (content-checked, renamed, size-capped); create ticket and enqueue job in one transaction. |
| ReviewService | Apply agent decision; write immutable audit record `{ticket, who, when, before, after, note}`. |
| EventBus | Publish ticket-changed events to the live channel. Events originate from both the API and background processing. |
| AuthService | Basic credential check and session/token. |

## 5. Data model

| Entity | Fields | Written by |
|---|---|---|
| Ticket | id, description, image_ref, status, created_at, updated_at | API, background processing |
| TriageResult | ticket_id, category?, priority?, confidence, reasons[], reader_name/version, rules_version, created_at | Background processing |
| Evidence | id, ticket_id, text, source, verified | Background processing |
| Job | id, ticket_id, state, attempts, lease_expires_at, last_error | API (enqueue), background processing |
| AuditEntry | id, ticket_id, actor, action, before, after, note, at | API |
| User | id, username, password hash | API |

## 6. Reliability and performance
- Persist before acknowledging a submission.
- Submit path is independent of triage latency.
- 20 concurrent submissions must be handled while the API stays responsive.
- Structured logs include the ticket id.
- Health endpoint available.

## 7. Security
- Upload type sniffing and size cap.
- No path traversal.
- Passwords hashed.
- No secrets in the repository.
- Synthetic sample data only, no PII.
- Login gates the queue and agent view; single "agent" role.

## 8. Configuration
Environment or file: upload limits, description length limit.

## 9. Testing
- **Integration:** submit → triaged; review and audit recorded.
- **Load:** 20 tickets at once → API stays responsive.
- **Inputs:** blank, huge, wrong file type, missing description → clear 4xx errors.

## 10. Open questions
- Login model for submitters vs agents?
- Retention of screenshots and audit data?
