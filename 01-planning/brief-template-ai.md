# AI Task Brief — Master Template

> **How to use this template:**
> Copy this file, rename it to reflect your task (e.g., `brief_user_auth_refactor.md`), and fill in every section. Delete placeholder text and comments (lines starting with `>`). The more precise your input, the better the AI's output.

---

## 1. Task Title

**Task:** [Short, action-oriented title — e.g., "Implement rate limiting middleware for the REST API"]

**Date:** YYYY-MM-DD
**Requested by:** [Name or role]
**Priority:** `Critical` | `High` | `Medium` | `Low`
**Estimated complexity:** `XS` | `S` | `M` | `L` | `XL`

---

## 2. Context

Explain the situation so the AI understands the *why* before touching the *how*. Include what exists today, what is broken or missing, and what success looks like from a business or product perspective.

### 2.1 Current System / Environment

- **Project / repo:** [Name and brief description]
- **Tech stack:** [e.g., Python 3.12, FastAPI, PostgreSQL 16, Redis, Docker]
- **Deployment target:** [e.g., AWS Lambda, bare VPS, Kubernetes cluster]
- **Codebase maturity:** [Greenfield | Active development | Legacy | Production-critical]

### 2.2 Problem Statement

Describe the specific pain point, bug, or gap. Be concrete. Avoid vague statements like "it's slow" — prefer "endpoint `/api/orders` takes >3 s under 50 concurrent users."

[Write 2–5 sentences describing the problem.]

### 2.3 Objective

One sentence that starts with a verb: "Build…", "Refactor…", "Migrate…", "Add…"

[e.g., "Add idempotency support to the `/api/payments/charge` endpoint so that duplicate POST requests within a 24-hour window return the original response without re-charging the customer."]

### 2.4 Background & Prior Art

Optional. Link to relevant docs, tickets, previous attempts, or design decisions that inform this task.

- [Link or description]
- [Link or description]

---

## 3. Technical Requirements

Specify *how* the solution must be built. Be explicit about interfaces, patterns, and integrations. Ambiguity here is the main cause of unusable AI output.

### 3.1 Language & Runtime

| Parameter | Value |
|---|---|
| Language | [e.g., Python 3.12] |
| Runtime / framework | [e.g., FastAPI 0.111] |
| Package manager | [e.g., uv / pip / poetry] |

### 3.2 Architecture & Patterns

- **Design pattern(s):** [e.g., Repository pattern, CQRS, Middleware, Factory]
- **Module structure:** [e.g., feature-based folders, flat, monorepo package]
- **State management:** [e.g., stateless, Redis-backed, in-memory]

### 3.3 Input / Output Specification

**Input:**
```
[Describe or paste the exact shape of the data coming in — JSON schema, function signature, CLI args, etc.]
```

**Output:**
```
[Describe or paste the expected output — response body, return type, file format, side effects, etc.]
```

**Example (happy path):**
```json
// Input
{
  "example_field": "example_value"
}

// Expected output
{
  "result": "expected_result"
}
```

### 3.4 Integrations & External Dependencies

| Service / Library | Purpose | Version / endpoint |
|---|---|---|
| [e.g., Redis] | [e.g., idempotency key storage] | [e.g., redis-py 5.x, `redis://localhost:6379`] |
| [e.g., SendGrid API] | [e.g., transactional email] | [e.g., v3, `/v3/mail/send`] |

### 3.5 Data Models

> Paste or describe any relevant database schemas, Pydantic models, TypeScript interfaces, or domain entities the solution must work with.

```python
# Example — replace with your actual models
class Order(BaseModel):
    id: UUID
    user_id: UUID
    status: Literal["pending", "paid", "cancelled"]
    total_cents: int
```

### 3.6 Error Handling Requirements

- [e.g., Raise `ValueError` for invalid UUIDs, not `Exception`]
- [e.g., All HTTP errors must return `{"error": {"code": str, "message": str}}`]
- [e.g., Log at `ERROR` level before re-raising; never swallow exceptions silently]

---

## 4. Constraints

Define boundaries the AI must not cross. Think of these as rules the solution must respect unconditionally.

### 4.1 Code Quality

- [ ] Type hints required on all function signatures (Python) / strict TypeScript mode
- [ ] Docstrings / JSDoc on all public functions and classes
- [ ] Maximum function length: [e.g., 50 lines]
- [ ] Linter / formatter: [e.g., Ruff, ESLint + Prettier — must pass with zero warnings]

### 4.2 Testing

- [ ] Unit tests required (framework: [e.g., pytest, Jest, Vitest])
- [ ] Minimum coverage: [e.g., 90% on new code]
- [ ] Integration tests required: `Yes` | `No` | `If applicable`
- [ ] Mocking strategy: [e.g., use `unittest.mock`, never hit real external services in tests]

### 4.3 Security

- [ ] No secrets or credentials hardcoded — use environment variables
- [ ] Input validation on all user-supplied data
- [ ] [e.g., No raw SQL string interpolation — use parameterized queries only]
- [ ] [e.g., Rate-limit-sensitive endpoints must log to the security audit trail]

### 4.4 Performance

- [ ] [e.g., Response time p95 ≤ 200 ms under 100 RPS on a t3.small]
- [ ] [e.g., No N+1 queries]
- [ ] [e.g., Redis reads must use pipelining when fetching >5 keys]

### 4.5 Prohibited Approaches

> Explicitly name what the AI must NOT do, even if it seems reasonable.

- ❌ Do not introduce [library/pattern] — [reason]
- ❌ Do not modify [file/module] — it is owned by another team
- ❌ Do not use global mutable state
- ❌ [Add your specific prohibitions]

### 4.6 Compatibility

- **Must not break:** [e.g., existing `/api/v1/` endpoints, current database schema]
- **Must remain compatible with:** [e.g., Python 3.11, Node 18 LTS]
- **Backward compatibility required:** `Yes` | `No`

---

## 5. Definition of Done

Every item below must be verifiably true before the task is considered complete. No partial credit.

### 5.1 Functional Criteria

- [ ] [Specific behavior 1 — e.g., "A duplicate POST within 24 h returns HTTP 200 with the original response body and does NOT trigger a new charge"]
- [ ] [Specific behavior 2]
- [ ] [Specific behavior 3]
- [ ] Edge cases handled: [list them explicitly — nulls, empty arrays, concurrent requests, etc.]

### 5.2 Tests Pass

- [ ] All existing tests continue to pass (`make test` exits 0)
- [ ] New unit tests cover the happy path and at least [N] edge cases
- [ ] Integration test confirms end-to-end flow against a real (or stubbed) dependency

### 5.3 Code Review Readiness

- [ ] No linter warnings (`make lint` exits 0)
- [ ] No type errors (`mypy` / `tsc --noEmit` exits 0)
- [ ] All functions have docstrings / JSDoc
- [ ] `CHANGELOG.md` updated (if applicable)

### 5.4 Documentation

- [ ] Inline comments explain *why*, not *what*, for any non-obvious logic
- [ ] README updated if new environment variables or setup steps are required
- [ ] API docs updated (e.g., OpenAPI schema, Postman collection) if public interface changed

### 5.5 Performance Validated

- [ ] [Specific benchmark — e.g., "Load test with 100 RPS for 60 s shows p95 latency ≤ 200 ms"]
- [ ] No memory leaks detected in profiling run (if applicable)

---

## 6. Deliverables

List exactly what the AI should produce. Be explicit about format and granularity.

| # | Deliverable | Format | Notes |
|---|---|---|---|
| 1 | [e.g., Implementation] | [e.g., Python module(s) with full type hints] | [e.g., Place in `src/middleware/`] |
| 2 | [e.g., Unit tests] | [e.g., pytest file] | [e.g., Place in `tests/unit/`] |
| 3 | [e.g., Migration script] | [e.g., Alembic `.py` file] | [e.g., Reversible] |
| 4 | [e.g., Updated README section] | [e.g., Markdown] | [e.g., "Configuration" section only] |

---

## 7. Out of Scope

Explicitly declare what this task does NOT cover to prevent scope creep.

- [e.g., Frontend changes — UI is handled in a separate ticket]
- [e.g., Migrating existing records — only new records are affected]
- [e.g., Performance optimization of unrelated endpoints]

---

## 8. References (Optional)

Links, docs, and prior context the AI should read before starting.

- [ ] [Internal design doc / Notion / Confluence link]
- [ ] [Relevant GitHub issue or PR]
- [ ] [External API documentation]
- [ ] [Architectural Decision Record (ADR) if applicable]

---