# Architecture

- **Backend:** Python 3.12, a FastAPI modular monolith (`apps/api`) plus a worker (`apps/worker`). Modules talk only through their `api.py`; `lint-imports` enforces this.
- **Domain logic:** `packages/core`. It is pure: no I/O, fully unit-tested.
- **Web:** a Next.js static export with a strict CSP (script hashes computed at build time). The typed client is generated from the OpenAPI spec.
- **Database:** Postgres 16.
  - Every tenant table carries `organization_id` and row-level security (ADR-012).
  - Global tables are a closed list.
  - Context reasons such as invitation links, training links and API tokens are named in ADR-012 amendments.
- **Queue:** Procrastinate on Postgres (ADR-003).
- **Scanner:** a pinned Prowler, read-only, with one container per scan (ADR-004).
- **Catalog:** common controls plus framework packs (ADR-011). One scan feeds every framework. Frameworks are content, never code paths.
- **Hosting:** AWS eu-south-2 (ADR-007). See `docs/specs/hosted-environment.md`; nothing is applied yet.
