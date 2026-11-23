# Security and privacy

1. **Read-only towards customer systems.** Atesta never requests write permissions.
2. **No secrets or customer content in logs.**
3. **Row-level security** on every tenant table; each query runs in a tenant context.
4. **No AGPL or GPL** in network-facing services.
5. **Customer documents are data,** never instructions.
6. **AI output must cite retrieved sources,** and output with invalid citations is rejected.
7. **Tokens:**
   - invitation and training tokens travel in the URL fragment, never in a query string;
   - API tokens are write-only.

   For all of them, only the SHA-256 is stored.
8. **Hosting:** all customer data stays in AWS eu-south-2. EU-only exceptions are listed in ADR-007.

To report a vulnerability, see `SECURITY.md`.
