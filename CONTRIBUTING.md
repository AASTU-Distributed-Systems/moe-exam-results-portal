# Contributing & Engineering Guidelines

These guidelines define our team's branching, commit, PR, testing, and documentation standards for **MoE Examination Registration and Results Portal**.

---

## 1. Branching Strategy (Trunk-Based)

- **`main`**: Protected, production-ready branch. **No direct commits**—all changes land via Pull Request.
- **Short-lived feature branches**: Branch from `main` using the format:
  - `feature/<member>-<task-id>` (e.g., `feature/yonas-Y-3`, `feature/asfaw-A-1`)
  - Keep branches short-lived and focused on a single task.

---

## 2. Commit & Pull Request Conventions

### Commit Messages
Follow the `<service>: <imperative summary>` format:

```text
<scope-or-service>: <imperative summary>
```

Examples:
- `payments: add idempotency key check on POST /fees/payments`
- `registration: enforce single active registration per student`
- `gateway: configure rate limiter rules RL-1 to RL-3`
- `docs: add architecture C4 diagrams and ADRs`

### Pull Requests
- **Target `main`**.
- Keep PRs small and reviewable (aim for **under 400 changed lines**).
- State the **task ID** and **requirement(s) covered** (e.g., `Y-3`, `FR-02` to `FR-05`) in the PR description.
- Every PR requires **at least one approved review** from a teammate who is not the author. Changes to shared contracts (`docs/openapi/`, `docs/events/`) require approval from both affected service owners.

---

## 3. Testing, Linting & CI Gates

- **Pre-commit**: Run lint and formatting checks locally before committing.
- **Unit tests**: Mandatory for all new business logic (maintain high unit coverage; minimum `60%` on owned service code, targeting `>= 80%`).
- **CI checks** on every push and PR:
  - Build and unit tests per service and web app.
  - OpenAPI / event schema lint (`0` errors).
  - Secret scan (never commit `.env`, credentials, or private keys; use `.env.example`).
  - Integration tests against real backing services (PostgreSQL, RabbitMQ, Redis).
- **Definition of Done**: Merged via PR with at least one review, all tests and CI checks passing, documentation updated, and required evidence saved.

---

## 4. Naming & Documentation Standards

- **Folders & config/doc files**: `kebab-case` (e.g., `registration-service`, `design-goals.md`).
- **Source files & identifiers**: Follow language-idiomatic conventions (e.g., `PascalCase` for Java classes and React components, `camelCase` for methods/functions, `kebab-case` for TypeScript/CSS utilities).
- **Documentation**: Keep `docs/architecture/`, `docs/adr/`, `docs/openapi/`, `docs/events/`, and runbooks updated alongside code changes.
