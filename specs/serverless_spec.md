# Support Ticket Triage – Serverless (Background Processing) Spec

Part of [spec.md](spec.md). Related: [api_spec.md](api_spec.md) · [frontend_spec.md](frontend_spec.md) · [infra_spec.md](infra_spec.md)

## 1. Scope
Everything that happens after a ticket is queued: durable job handling, reading the screenshot, classification, evidence verification, priority, gating and saving the result. The data model and ticket lifecycle are defined in [api_spec.md](api_spec.md).

Principles:
- Runs with no AI model, API key, account or internet access.
- Priority is deterministic and rule-based.
- Evidence is verified against its source.
- Never guess on bad input.
- Crash-safe.

## 2. Flow
worker claims job → reader → classify → verify evidence → priority → gate → save result → emit event

Status moves `queued → processing → triaged | needs_review`.

## 3. Modules

| Module | Responsibility |
|---|---|
| JobQueue (durable) | `enqueue`, `claim` (atomic, with lease), `heartbeat`, `complete`, `fail(retry)`, `reclaim_expired`. |
| Worker | Claim → run pipeline → persist → emit event. Configurable concurrency; idempotent per ticket. |
| Reader interface | `read(image_bytes) → {text, confidence, meta}`; implementation chosen by config. |
| Classifier | Keyword/pattern rule table per category with weights; scores description and screenshot text; returns ranked candidates and matched snippets. |
| EvidenceVerifier | Each evidence snippet must literally appear (case/whitespace normalised) in the description or screenshot text; otherwise discarded and counted. |
| PriorityEngine | Explicit rule table (category base priority + escalation keywords such as "all users", "outage", "cannot work"). Returns priority and rule id. Pure function. |
| TriageGate | Decides between `triaged` and `needs_review` (see section 5). |

## 4. Reader (swappable component)
- Single interface, selected by config.
- Options: text-recognition reader, rules/simulated reader, optional AI reader (off by default).
- The system is fully functional with offline readers.
- Contract tests run against every reader implementation.
- Low-quality or rotated images yield low confidence → `needs_review`, never a guess.

## 5. Triage gate
Sets `needs_review` with `category = null` when any of these hold:
- reader confidence below threshold
- text empty or too short
- top category score below minimum
- tie between top categories
- description and screenshot disagree
- no verified evidence remains
- processing failure

## 6. Reliability
- Jobs survive a worker crash.
- `processing` jobs carry a lease/heartbeat; expired leases return to `queued`.
- Retries are capped. Failed after N retries → `needs_review` with reason `processing_failed`.
- Processing is idempotent: a re-run never duplicates evidence or audit entries.
- Processing latency never blocks the submit path.
- Structured logs include the ticket id.

## 7. Configuration
Environment or file:
- reader selection
- confidence thresholds
- retry count and lease duration
- concurrency
- AI reader toggle (default off)

## 8. Testing
- **Unit:** classifier, evidence verifier, priority rules, gate.
- **Contract:** every reader implementation.
- **Resilience:** kill the worker mid-job → resumes after restart, nothing lost.
- **Load:** 20 tickets at once → all processed.
- **Inputs:** the 5 provided samples, plus blank, rotated/blurry, and text-vs-screenshot contradiction cases.
- **Reader swap:** change config → system still works.

## 9. Open questions
- Confidence thresholds (tune on samples).
