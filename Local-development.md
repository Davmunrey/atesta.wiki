# Local development

```bash
uv sync --all-packages
uv run ruff check . && uv run ruff format --check .
uv run mypy && uv run lint-imports
docker compose up -d postgres   # without the URL below, database tests are skipped
ATESTA_TEST_DATABASE_URL=postgresql+psycopg://postgres@localhost:5432/postgres uv run pytest
cd apps/web && pnpm install && pnpm test && pnpm lint
```

- **Running the API** needs a migrated database, a session key and the local sign-in server, the fake Cognito `apps/api/devtools/fake_cognito.py`. Every step is in `apps/api/devtools/README.md`.
- **Builds and e2e** run on Node 22. Build the static export, then run `scripts/csp.ts` and Playwright.
- **Draft framework packs** are visible only with `ATESTA_CATALOG_INCLUDE_DRAFTS=true` in a dev environment.
- **Demo organization:** `npx -y node@22 scripts/demo-seed.ts` from `apps/web`. See `docs/runbooks/demo.md`.
