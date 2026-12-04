---
name: docs-backend-django
description: Work safely and efficiently on the Django backend of La Suite Docs. Use this skill when modifying Python/Django backend code, API endpoints, serializers, permissions, models, migrations, Celery tasks, database queries, tests, or backend configuration.
---

# Docs Django backend

The backend lives in `src/backend/` and runs in the `app-dev` compose service
(mounted on `/app`, `DJANGO_CONFIGURATION=Development`, API on
http://localhost:8071). The Celery worker is `celery-dev`, on the same image.

## Commands

Use the Makefile and the `bin/` wrappers: they set the Docker user, the
environment and the configuration. Never call `python manage.py` from the host.

| task | command |
|---|---|
| start the backend services | `make run-backend` (`make status`, `make logs`) |
| management command | `./bin/manage <command>` (e.g. `./bin/manage check`) |
| migrations | `make makemigrations`, `make migrate` |
| shells | `make shell`, `make dbshell` (PostgreSQL on `localhost:15432`) |
| tests, all | `./bin/pytest -n auto` |
| tests, focused | `./bin/pytest -n auto path/to/test.py::test_name -x -q --tb=short` |
| lint, files you touched (paths relative to `src/backend/`) | `docker compose run --rm app-dev ruff check core/models.py` |
| lint, all | `make lint` (ruff format, ruff check --fix, pylint) |

- `bin/pytest` runs pytest in `app-dev` with `DJANGO_CONFIGURATION=Test` and
  accepts every pytest option.
- `make lint` rewrites files (`ruff format`, `ruff check --fix`): review the
  diff afterwards. `make lint-pylint` only checks the files changed from
  `origin/main`, so fetch it first.

Run the focused tests first, then the affected module, and the full suite only
once at the end.

## Docs specifics

- **The content of a document is not in the database.** It lives in the
  collaboration server (yhub) and is read and written through
  `core/services/yhub_services.py` (`YHubService`: `get_ydoc`, `create_ydoc`,
  `delete_ydoc`, `restore_ydoc`, `reset_ydoc`, `migrate`,
  `reset_connections`). It is called synchronously by document creation from
  a file, `duplicate` and `formatted-content`, and from Celery tasks for
  delete, restore and access changes. `Document.content`, `save_content` and
  the S3 object versions are gone; `file_key` only survives as a pointer for
  the migration of legacy documents.
- **Endpoints**: `documents/{id}/content/` (GET and PATCH),
  `documents/{id}/versions/` and `documents/{id}/can-edit/` are removed.
  `documents/{id}/content-updated/` is called by yhub,
  `documents/{id}/accesses/me/` is new, and
  `documents/{id}/formatted-content/` reads the content from yhub.
- **Service-to-service auth**: the backend signs with `JWT_PRIVATE_KEY`
  (`core/services/jwt_services.py`) and publishes its keys on
  `/api/v1.0/jwks`; yhub signs with `YHUB_JWT_PRIVATE_KEY` and publishes
  `/collaboration/jwks/v1`. Dev keys are generated in `data/jwt/` by
  `make bootstrap`.
- **Legacy documents**: `./bin/manage migrate_documents` hands the S3 content
  of existing documents to yhub (resumable, idempotent); `SOFT_MIGRATION=true`
  on yhub seeds a document on first open. See `UPGRADE.md`.
- **Search**: full-text indexing with `./bin/manage index`.
- **Load-test tooling**: `src/backend/loadtest/` is a separate Django
  application, only installed by the `LoadTest` configuration (a subclass of
  `Production`); `LOAD_TEST_TOOLS_ENABLED` is pinned to `False` in
  `Production` and never read from the environment. Anything added for load
  tests goes there, not in `core`.
- **Permissions** are computed by `get_abilities(user)` on each model
  (`Document`, accesses, invitations, comments…) and enforced by the classes of
  `core/api/permissions.py` (`DocumentPermission` maps the action to an
  ability). A document's rights come from the document and all its ancestors
  in the tree:
  - the user's accesses, direct or through a team, the highest role winning
    (`get_role`, `RoleChoices`: reader, commenter, editor, administrator,
    owner);
  - the link reach and role (`LinkReachChoices`: restricted, authenticated,
    public; `ancestors_link_definition`, `computed_link_reach`);
  - soft deletion: a document under a deleted ancestor (itself included)
    answers 404 to everyone but its owner, and to everyone once the trashbin
    cutoff is past.

  The abilities are serialized to the frontend, and yhub reads them from
  `GET /documents/{id}/abilities/` to accept or refuse a connection
  (`src/yhub-server/src/authz-cache.ts`): changing one changes what both allow.
- **New setting**: read it in `impress/settings.py` and document it in
  `documentation/env.md`. In `post_setup`, change lists and dicts in place, as
  a reassignment is ignored.
- **Style**: Ruff enforces the line length (88), double quotes and the import
  order (future, stdlib, django, third-party, `core`, first-party, local).
  No `print` (T20, CI rejects it). Use specific exceptions, f-strings and
  type hints such as `list[str]`.

## Tests

- Tests are split per endpoint and action:
  `core/tests/documents/test_api_documents_<action>.py`. Glob for the file
  before creating one.
- Build data with `core/factories.py`.
- Mock yhub, never call it. The `yhub_content` fixture of
  `core/tests/conftest.py` fakes `YHubService.get_ydoc`; patch the other
  `YHubService` methods the same way. Celery tasks run inline
  (`CELERY_TASK_ALWAYS_EAGER=True` in `Test`).
- Use the `settings` fixture of pytest-django, not `override_settings`.
- Pin the query count of list and detail endpoints with
  `django_assert_num_queries`, as the existing tests do.
- For a permission change, cover anonymous, authenticated without access, each
  relevant role, and each link reach.

## Checklist

- **Queries**: no N+1 or query in a loop; `select_related` and
  `prefetch_related` only where the relation is actually traversed; no
  unbounded queryset; an index for a new frequent lookup.
- **Writes**: `transaction.atomic()` around related writes; no
  check-then-create race (use a constraint or `get_or_create`); Celery tasks
  idempotent, given IDs rather than objects, and scheduled with
  `transaction.on_commit` when they depend on the transaction.
- **Authorization**: never trust the frontend; filter the queryset by what the
  user may see rather than checking after fetching; an ID from the request must
  not reach another user's object.
- **API contract**: status codes, error shape, nullable vs missing fields,
  pagination. Search the frontend for the endpoint before changing its
  response.
- **Migrations**: check that `makemigrations` generated only the intended
  change, and that it is safe for a rolling deployment: no long lock or table
  rewrite, no non-null column without a default on a populated table, no code
  depending on the schema before every instance has migrated. Keep large data
  migrations apart from schema changes.
- **Redis** is a cache: never the only copy of state or of an authorization
  decision.

## Before finishing

Review `git diff` for unrelated changes, then report what changed, the tests
and lint actually run, and what was not verified. Never claim a check passed
without running it.
