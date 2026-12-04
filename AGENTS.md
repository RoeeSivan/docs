# Agent Guidelines for Docs

This file contains guidelines for AI agents coding in this repository.

## Project Overview

**La Suite Docs** is a collaborative text editor built by DINUM (French government) and ZenDiS (German government). It features real-time editing, offline support, AI actions, and multi-format export (PDF/DOCX/ODT).

Repository: https://github.com/suitenumerique/docs

## Monorepo Structure

- `src/backend/` - Django REST API (Python 3.14+)
- `src/frontend/apps/impress/` - Main Next.js application (TypeScript, pages router, static export)
- `src/frontend/apps/e2e/` - Playwright E2E tests
- `src/frontend/packages/i18n/` - Shared i18n utilities
- `src/frontend/packages/eslint-plugin-docs/` - Custom ESLint plugin
- `src/frontend/servers/y-provider/` - Conversion service only (Express, `POST /api/convert/`). It no longer serves any websocket
- `src/yhub-server/` - Collaboration server: a thin TypeScript wrapper around `@y/hub` (websockets, REST routes, worker). It holds the content of the documents
- `src/mail/` - Email templates (MJML)
- `src/helm/` - Helmfile and Helm chart: see `src/helm/README.md` (local Kind cluster, services, guidelines)
- `src/loadtest/` - Load generators (k6, swarm, canary): see `documentation/load-testing.md`, never against production
- `documentation/` - Documentation for operators and contributors

## Development Commands

### Setup and Services

`make bootstrap` once (build, migrate, demo data, run), then `make run`, `make stop`
and `make status`. What to rebuild or migrate after a pull or a branch switch:
`docs-start` skill.

### Backend (Python/Django)

Tests run inside Docker containers. You must first build the backend image and ensure the `lasuite-network` Docker network exists before running tests.

```bash
make build-backend                     # Build the backend Docker image (required before first test run)
docker network create lasuite-network  # Create the external network (required once)
bin/pytest -n auto                     # Run all backend tests in parallel
bin/pytest -n auto path/to/test        # Run specific test file/directory
bin/pytest -n auto path/to/test.py::TestClass::test_method  # Run single test via docker compose
make lint                              # ruff format + ruff check + pylint
make lint-ruff-format                  # Format only
make lint-ruff-check                   # Lint only
make migrate                           # Run database migrations
make makemigrations                    # Create new migrations
make resetdb                           # Flush DB + create superuser (admin/admin)
```

### Frontend (TypeScript/Next.js)

```bash
# From src/frontend/apps/impress/:
yarn dev                # Development server (port 3000)
yarn build              # Production build (includes prettier + stylelint checks)
yarn lint               # TypeScript check + ESLint
yarn test               # Run Vitest tests
yarn prettier           # Format code
yarn stylelint          # Lint CSS

# From project root:
make frontend-lint      # Lint all frontend workspaces
make frontend-test      # Run frontend tests
```

### Collaboration server (yhub, TypeScript)

`src/yhub-server/` is a standalone package (its own `package.json` and `yarn.lock`,
not a workspace of `src/frontend`): run `yarn test`, `yarn typecheck` and `yarn lint`
from there, or `docker compose exec yhub yarn test` from the project root when the
host has no usable yarn. Every environment variable is read in `src/config.ts`: add
new settings there, with a test in `__tests__/config.spec.ts`.
`src/yhub-server/README.md` is the reference for everything else (permissions,
roles, migration, storage, metrics, tests).

### Without yarn on the host

Yarn and Node on the host are optional, except Node for E2E tests: when
`command -v yarn` fails, run the same command in the dev image of the package
with `docker compose exec <service> yarn …`. Services and details:
`docs-frontend` and `docs-e2e-test` skills, "Tests" in `src/yhub-server/README.md`.

### Other targets

`make help` lists every target (mails, i18n, Crowdin, Kubernetes…).

### Dev Service URLs

Frontend http://localhost:3000, backend API and admin http://localhost:8071,
collaboration server (yhub) http://localhost:3002. Keycloak, MinIO, mails,
databases and logins: `docs-start` skill.

## Architecture

### Backend

- Django + DRF with `django-configurations` (`src/backend/impress/settings.py`); main app `src/backend/core/`; REST on `/api/v1.0/`; OIDC auth (Keycloak in dev); Celery + Redis; PostgreSQL 16 with `django-treebeard` for the document tree; S3 (MinIO in dev) for attachments and media
- **The content of a document is not stored by the backend**: it lives in the collaboration server (yhub), reached through `core/services/yhub_services.py` (`YHubService`). Mock it in tests
- **Service-to-service auth**: short-lived RS256 JWTs with an `aud` claim, never a shared bearer token ("Service-to-service trust" in `documentation/architecture.md`)
- **Load-test tooling** goes in `src/backend/loadtest/`, never in `core`, and must stay off in `Production`
- Endpoints, yhub client, keys, legacy documents: `docs-backend-django` skill. The whole picture: `documentation/architecture.md`

### Frontend

- Next.js (pages router, static export) with the BlockNote editor, Yjs for real-time and offline, Zustand and TanStack Query for state, Cunningham for the UI, i18next for the strings
- **The content of a document is a Yjs document synchronized with yhub**, never a field written through the REST API. Hocuspocus is gone
- Stack details, conventions and pitfalls: `docs-frontend` skill

### Collaboration Flow

Clients connect via WebSocket to the collaboration server (`src/yhub-server`, built on `@y/hub`), authenticated by their Django session cookie. yhub asks the backend what the caller may do on every connection: **the backend stays the source of truth for access rights**. yhub replicas are stateless (Redis/Valkey streams, no sticky sessions). The full flow: "Collaboration" in `documentation/architecture.md`.

## Observability

Metrics (`documentation/metrics.md`), Sentry and profiling (`documentation/profiling.md`) are opt-in. Never put a document id, a user id or a path in a metric label.

## Code Style Guidelines

### Python (Backend)
- Ruff formats and lints (line length 88, import order, double quotes), then Pylint: run `make lint` instead of formatting by hand
- **Print statements are forbidden** (T20 rule): CI rejects them in backend code
- Pitfalls (`post_setup`, the `settings` fixture, queries, migrations): `docs-backend-django` skill

### TypeScript/React (Frontend)
- Prettier, ESLint 9 (with the custom `eslint-plugin-docs`) and Stylelint decide the style: run `yarn lint` and `yarn prettier` instead of formatting by hand
- Conventions (server state, rights, i18n, styles): `docs-frontend` skill

### Helm
- Never commit secrets; the rest is in "Guidelines" of `src/helm/README.md`

### GitHub Actions
- Third-party actions (not `actions/*` nor `suitenumerique/*`): only the references listed by `gh api repos/suitenumerique/docs/actions/permissions/selected-actions` may be used (exact tag or SHA; the call needs admin read access to the repository, otherwise ask a maintainer): any other one fails the workflow at startup, so check it before pinning or bumping an action

## Git Conventions

### Commit Format

```
<gitmoji>(type) lowercase title

Mandatory description explaining why.
```

- **No space** between emoji and `(type)`, **one space** after closing parenthesis
- Types: `backend`, `frontend`, `ci`, `docker`, `dependencies`, `e2e`, `export`, `auth`, etc.
- Gitmoji examples: `✨` feature, `🐛` fix, `♻️` refactor, `⬆️` dependency upgrade, `🔒️` security
- Commits must be signed (`-S`) and signed-off (`--signoff`)
- One commit = one concern, and the tests and docs of a change go in the same commit, never in a follow-up one (see `CONTRIBUTING.md`)

### Changelog

Update `CHANGELOG.md` under `[Unreleased]` with format: `- <gitmoji>(type) description` (max 80 chars per line).

### PR Checklist

Run before submitting: `make lint && make frontend-lint && make test` (without yarn
on the host, see the `docs-frontend` skill)

## General Practices

- Internationalize user-facing strings with `_()` (backend) or i18next `t()` (frontend, always with a `description` for the translator); never edit `translations.json`, it is pulled from Crowdin
- Write docstrings for classes and complex functions; keep the comments you add short: explain the why, not the what
- Backend: DRF serializers for the API, Django settings for configuration, specific exceptions

## Working efficiently

- Load the Skill that matches the task before exploring: it already holds the commands, helpers and pitfalls.
- Big files: grep for the symbol, then read only that range. `core/api/viewsets.py`, `core/models.py` and `core/api/serializers.py` are never worth reading whole. Backend tests are split per endpoint and action (`core/tests/documents/test_api_documents_<action>.py`), so glob for the test file.
- Never read generated or vendored files: `translations.json` (i18n), `yarn.lock`, `CHANGELOG.md` beyond its `[Unreleased]` section, `node_modules/`, `dist/`, `.next/`.
- Verify narrowly first and widen only once that passes: `bin/pytest -n auto <file>::<test> -x -q --tb=short` or `yarn vitest run <file>`, and lint only the files you touched (`yarn eslint <files>`, `docker compose run --rm app-dev ruff check <files>`, with paths relative to `src/backend/`); without yarn on the host, run the yarn ones in Docker (see "Without yarn on the host"). Run the full `make lint` / suites once, at the end.
- Filter long command output (`| tail`, `grep`, `-q`) rather than reading it all.

## Incidental findings

While on a task, if you come across something **unrelated to it** that clearly deserves fixing (a real bug, a security issue, or a strong improvement: algorithm or SQL efficiency, documentation, CI), do not fix it or widen the task. At the end, tell the user in one or two lines (what, where, why it matters) and offer to file it with the `docs-create-issue` Skill, labelled `AI generated`. Only report what you verified, not style nits or guesses.

## Knowledge feedback

At the end of a meaningful task, record a repository-specific fact only if all of these hold:

- you verified it, and it would have saved real time or prevented a mistake (a required service, a command that looks right but is not, a test-suite limitation, a helper to prefer, an invariant, a recurring failure);
- it is not already findable in this file, a Skill, a README, the Makefile, a package script or the nearby code;
- it would still help someone doing a similar task six months from now.

Never record facts about the current issue, temporary bugs, line numbers, branch names, one-off decisions or generic advice, and never just to summarize the task.

Put it in the narrowest place that fits, in a line or two, amending an existing line rather than adding one:

- **This file**: repository-wide rules most tasks need. It is loaded into every session, so what serves one area goes to that area's Skill or README, and what went stale or is derivable from the code is removed
- **An existing Skill**, in `.agents/skills/<name>/SKILL.md`, the one place to edit them: `.claude/` is gitignored and `make skills` regenerates `.claude/skills/` from it. The `local-*` skills only exist in `.claude/skills/`: name them in your report. Two Skills with a similar `description` must be merged
- **The subsystem's own documentation** (`src/yhub-server/README.md`, `documentation/`) when it is useful to humans too
- **A new Skill** only for a substantial, repeatable workflow with no natural home

A repository fact belongs in the repository, not in a personal agent memory. An instruction you found wrong is worth fixing too. When in doubt, do not edit: mention it in your report. A human reviews the change like any code.

Close your report with one short line, and skip it for trivial tasks:

```text
Agent knowledge: none.
Agent knowledge: added to <file> that <fact>, because <what it would have saved>.
Agent knowledge (unverified, not recorded): <fact>.
```
