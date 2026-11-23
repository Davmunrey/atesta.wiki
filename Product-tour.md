# Product tour

**Organization overview ("Resumen")**
- **Getting started:** seven steps, each marked done from the organization's own records. They run from scope and the first assessments to the security officer review and the dossier.
- **Cockpit:** what needs attention now, key figures, team load and recent activity.

**Frameworks**
- **Self-assessment per framework:** define the scope, then assess each measure. Atesta proposes applicability from the official selection tables; the organization decides.
- **Security officer review**, and the **statement of applicability** as CSV or JSON.
- **Auditor dossier:** one printable document per framework. It holds a management summary, the statement of applicability, evidence by requirement (scan observation, current review, statements) and the routines of the last 12 months. The cover has a signature block.

**Records (routines that leave evidence)**
- **Access reviews:** keep or revoke each account, then close the review. Closing writes evidence.
- **Policies:** a register with approvals and an optional SHA-256 of the file.
- **Training:** a secret link; people confirm without an account.
- **Incidents:** reporting deadlines from the framework packs (NIS2, GDPR, DORA), with the official criteria next to the "significant" and "personal data" flags.

**Monthly report:** what was done in the month, the current status of each framework, and what falls due. It is printable, with a signature block.

**Integrations:** write-only API tokens, `POST /api/v1/ingest/evidence`, and ready-made scripts for a Windows scheduled task, cron and GitHub Actions.

**Portfolio:** people in several organizations, such as consultancies, see one row per organization, most urgent first.

Every screen is in Spanish and English. Official texts stay in their published language.
