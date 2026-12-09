# Contributing & Engineering Guidelines

These guidelines define our team's branching, commit, testing, and documentation standards for **MoE Examination Registration and Results Portal**.

---

## 1. Branching Strategy

- **`main`**: Protected, production-ready branch. **No direct commits**—only updated via reviewed Pull Requests from `develop`.
- **`develop`**: Integration branch. All feature and fix branches are created from `develop` and merged back into `develop` via Pull Request.
- **Feature / fix branches**:
  - Format: `<ISSUE-KEY>-<short-kebab-name>` (e.g., `MOE-12-registration-idempotency`) or `<type>/<short-kebab-name>` (e.g., `docs/architecture-diagrams`).

---

## 2. Commit & Pull Request Conventions

### Commit Messages
Use a consistent prefix with an optional issue key:

```text
<ISSUE-KEY> <type>: <short description>
```

Or without an issue key:

```text
<type>: <short description>
```

Allowed types:
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code improvement without changing behavior
- `docs`: Documentation updates
- `test`: Adding or updating tests
- `chore`: Build, CI, or tooling maintenance

### Pull Requests
- Include the issue key (if applicable) and a concise summary in the PR title.
- Target `develop` (except release PRs from `develop` to `main`).
- Every PR must pass CI checks and receive at least one approved review before merging.

---

## 3. Testing, Linting & CI Gates

- **Pre-commit**: Run lint and formatting checks locally before committing.
- **Unit tests**: Mandatory for all new business logic; maintain high test coverage (target `>= 80%` on core service logic).
- **CI checks** on every push and PR:
  - Dependency vulnerability scan (fail on high/critical advisories).
  - Lint, static typecheck / compile, and unit tests with coverage.
  - Service and frontend build verification.
  - Integration tests against real backing services (PostgreSQL, RabbitMQ, Redis).
- **Secrets**: Never commit `.env` files, credentials, or private keys. Use `.env.example` for templates.

---

## 4. Naming & Documentation Standards

- **Folders & config/doc files**: `kebab-case` (e.g., `registration-service`, `design-goals.md`).
- **Source files & identifiers**: Follow language-idiomatic conventions (e.g., `PascalCase` for Java classes and React components, `camelCase` for methods/functions, `kebab-case` for TypeScript/CSS utilities).
- **Documentation**: Keep `docs/architecture/`, `docs/adr/`, `docs/openapi/`, `docs/events/`, and runbooks up to date alongside code changes.
