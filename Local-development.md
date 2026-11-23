# Local development

```bash
uv sync --all-packages
uv run ruff check . && uv run ruff format --check .
uv run mypy && uv run lint-imports && uv run pytest
cd apps/web && pnpm install && pnpm test && pnpm lint
```

- **Local sign-in** uses the fake Cognito server, `apps/api/devtools/fake_cognito.py`.
- **Builds and e2e** run on Node 22. Build the static export, then run `scripts/csp.ts` and Playwright.
- **Draft framework packs** are visible only with `ATESTA_CATALOG_INCLUDE_DRAFTS=true` in a dev environment.
- **Demo organization:** `npx -y node@22 scripts/demo-seed.ts` from `apps/web`. See `docs/runbooks/demo.md`.
