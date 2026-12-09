# Support Ticket Triage – Infrastructure and Delivery Spec

Part of [spec.md](spec.md). Related: [api_spec.md](api_spec.md) · [serverless_spec.md](serverless_spec.md) · [frontend_spec.md](frontend_spec.md)

## 1. Scope
Cloud infrastructure for Azure, defined as code and **not deployed**, plus local run and delivery requirements. Local operation must need no AI model, API key, account or internet access.

## 2. Logical components
Frontend · Backend API · Durable store · Worker · Reader (pluggable) · Infrastructure as code

## 3. Cloud resources to define
- Web hosting for frontend and API
- Worker compute
- Managed database
- Object storage for screenshots
- Queue service (optional)
- Secrets store
- Logging and monitoring
- Network and identity basics

## 4. Rationale to document
A short note covering:
- cost
- simplicity
- independent worker scaling
- queue durability
- secrets handling

## 5. Constraints
- Validate and lint locally; no deployment.
- No secrets in the repository.
- Runtime settings come from environment or file (see the configuration sections of [api_spec.md](api_spec.md) and [serverless_spec.md](serverless_spec.md)).
- Health endpoint used for liveness and readiness.

## 6. Delivery
- One command starts API, worker, frontend and store from a clean checkout.
- Seed script and synthetic samples (no PII).
- README: start command and what was built.
- Short note: approach, decisions, omissions and why, next-week plan, AI-tool usage.
- Git repository with full history.

## 7. Verification
- Infrastructure definitions pass local validation and lint.
- A clean checkout starts with the single command, offline.
- A worker restart loses no jobs.

## 8. Open questions
- Retention of screenshots and audit data?
