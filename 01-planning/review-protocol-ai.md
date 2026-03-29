# AI Code Review Protocol

> **How to use this checklist:**
> Run through all 5 points **before every commit** of AI-generated code. Each point has a key question, specific things to check, and common failure patterns to watch for. A point only passes when every sub-item is confirmed. No partial passes.

---

## Point 1 — Library Hallucinations

**Key question:** Does every import actually exist, and is it safe to use?

The AI may reference libraries, modules, or specific functions that do not exist, have been deprecated, or were invented entirely. This is one of the most common and silent failure modes — the code looks plausible until you try to run it.

**What to check:**

- [ ] Every `import` / `require` / `use` statement resolves to a real, published package
- [ ] The specific **function or method** the AI called exists in the version you are running — check the official docs, not just the package name
- [ ] The package is actively maintained (last release not older than ~12 months, no archived repo)
- [ ] No known critical CVEs in the version being pulled in — run `pip audit`, `npm audit`, or equivalent
- [ ] The package is compatible with your current runtime version

**Red flags:**
- Import paths that look slightly off (`fastapi.middleware.cors` vs `starlette.middleware.cors`)
- Method signatures that don't match the installed version
- Packages with zero downloads or a single commit history

---

## Point 2 — Business Logic Errors

**Key question:** Do the calculations and rules produce the correct result for all cases, including edge cases?

The AI understands structure well but frequently fails on domain-specific math, precision requirements, and non-obvious business rules. The code will run without errors and still produce wrong results.

**What to check:**

- [ ] **Monetary values** are handled with integer cents or a `Decimal` type — never `float`
- [ ] Rounding behavior is explicit and matches your domain rules (e.g., always round up for billing, banker's rounding for reporting)
- [ ] Cumulative calculations (totals, running balances, percentages) are verified manually against at least one known input/output pair
- [ ] Conditional logic covers all branches — trace each `if/else` path by hand
- [ ] Off-by-one errors in loops, pagination, and date ranges are checked
- [ ] Timezone handling is explicit — no naive `datetime` objects where timezone-aware ones are required

**Edge cases to test manually:**
- Zero values, empty collections, null inputs
- Maximum and minimum boundary values
- Concurrent execution of the same logic (race conditions)

---

## Point 3 — Security

**Key question:** Is the code correct AND safe, or just correct?

Functionally working code and secure code are not the same thing. The AI optimizes for making the happy path work. It will frequently omit input validation, use unsafe defaults, or expose sensitive data without any warning.

**What to check:**

- [ ] **SQL / NoSQL injection:** All database queries use parameterized statements or an ORM — no string interpolation in queries
- [ ] **Input validation:** Every value coming from outside the system (HTTP request, file upload, env var, CLI arg) is validated and sanitized before use
- [ ] **Credentials & secrets:** No API keys, passwords, tokens, or connection strings hardcoded anywhere — all must come from environment variables or a secrets manager
- [ ] **Authentication & authorization:** If the code touches protected resources, it verifies identity and permissions — not just one of the two
- [ ] **Error messages:** Exceptions and error responses do not leak stack traces, internal paths, or system details to the caller
- [ ] **Dependencies:** No new dependency was introduced that requires elevated permissions beyond what the task needs

**Common AI-generated patterns to reject immediately:**
- `password = "admin123"` or any hardcoded credential, even in tests
- `query = f"SELECT * FROM users WHERE id = {user_id}"`
- Catching broad exceptions and returning `200 OK` regardless

---

## Point 4 — Brief Compliance (Context Loss)

**Key question:** Did the AI actually follow the brief, or did it drift?

The longer the context window, the more likely the AI is to silently forget constraints, invent its own architecture, or solve a slightly different problem than the one specified. This is not always obvious — the code may look good while violating requirements defined earlier in the brief.

**What to check:**

- [ ] Every **constraint listed in the brief** is respected — go through them one by one
- [ ] The **input/output specification** matches exactly — field names, types, and structure
- [ ] No **prohibited libraries or patterns** from the brief's "Out of Scope" or "Constraints" sections were introduced
- [ ] The **module structure** follows the project conventions specified, not what the AI considered convenient
- [ ] The **Definition of Done criteria** are all met — use the brief's DoD as your final checklist
- [ ] No extra functionality was added that was not requested (scope creep in the output)

**How to run this check efficiently:**
Open the brief side by side with the generated code. Go constraint by constraint. If the brief is not available, do not merge — retrieve it first.

---

## Point 5 — Stack-Specific Validation *(customize this)*

**Key question:** Does the code pass the standards specific to *your* project and environment?

This point belongs to you. It captures the checks that are not universal but are non-negotiable in your specific stack. Fill it in once per project and keep it updated as your standards evolve.

**Template — replace with your own rules:**

- [ ] **Tests execute correctly:** New tests are not skipped, not always-passing, and actually exercise the new code path (`pytest -v`, `jest --verbose`)
- [ ] **No sensitive data in logs:** Personally identifiable information, tokens, and internal IDs are masked or excluded from all log statements
- [ ] **Architecture standards:** The code follows your team's agreed patterns (e.g., no business logic in controllers, no direct DB access outside the repository layer)
- [ ] **[Your rule]:** [What to check]
- [ ] **[Your rule]:** [What to check]

**Examples by stack to inspire your version:**

| Stack | Example custom check |
|---|---|
| Django | Migrations generated and reviewed for destructive operations |
| React | No `useEffect` with missing dependencies; no inline styles breaking the design system |
| Go | Error values always checked, never assigned to `_` in production code |
| Any | `console.log` / `print` debug statements removed before commit |

---

## Review Result

| Point | Status | Notes |
|---|---|---|
| 1. Library Hallucinations | `Pass` / `Fail` / `N/A` | |
| 2. Business Logic | `Pass` / `Fail` / `N/A` | |
| 3. Security | `Pass` / `Fail` / `N/A` | |
| 4. Brief Compliance | `Pass` / `Fail` / `N/A` | |
| 5. Stack-Specific | `Pass` / `Fail` / `N/A` | |

**Outcome:** `Ready to commit` | `Needs revision` | `Blocked — escalate`

**Reviewed by:** [Name]
**Date:** YYYY-MM-DD
**Linked brief:** [filename or ticket]

---