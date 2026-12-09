# Support Ticket Triage – Frontend Spec

Part of [spec.md](spec.md). Related: [api_spec.md](api_spec.md) · [serverless_spec.md](serverless_spec.md) · [infra_spec.md](infra_spec.md)

## 1. Context
Staff submit an IT problem (short description + screenshot). A support agent starts the day with a prepared, prioritised queue. Endpoints, data shapes and the ticket lifecycle are defined in [api_spec.md](api_spec.md).

## 2. Submit page
- Fields: description (required, length-limited); screenshot (required, image types only, size limit).
- Client-side validation with clear errors.
- On success, show the ticket ID and a link to the queue.
- Never blocks on triage; shows `queued` immediately.
- Uses `POST /tickets`.

## 3. Queue page
- Columns: ID, submitted time, description snippet, status, category, priority, needs-review flag.
- Updates live (push, with polling fallback); no manual refresh.
- Sort/filter by priority and status; needs-review first by default.
- Stays responsive with 20+ simultaneous tickets.
- Uses `GET /tickets`, `GET /events`.

## 4. Agent view (ticket detail)
- Screenshot beside the suggestion panel, with image zoom.
- Suggestion: category, priority, confidence, evidence list (source: `description` | `screenshot_text`), and the priority rule that fired.
- `needs_review`: show reasons (unreadable, low confidence, contradictory, failed) and **no pre-filled category**.
- Actions: accept, or change category/priority with an optional note.
- Change history shown.
- Uses `GET /tickets/{id}`, `GET /tickets/{id}/screenshot`, `POST /tickets/{id}/review`.

## 5. Login
- Simple login gating the queue and agent view; single "agent" role.
- Uses `POST /auth/login`.

## 6. UX and accessibility
- Loading, empty and error states.
- Keyboard accessible.
- API errors arrive as `{ error: { code, message } }` and are shown clearly.

## 7. Testing
- 20 tickets at once → UI stays responsive and updates without refresh.
- Submit validation: blank, oversized, wrong file type, missing description.
- `needs_review` tickets show reasons and an empty category.
- Live updates fall back to polling when push is unavailable.

## 8. Open questions
- Login model for submitters vs agents?
