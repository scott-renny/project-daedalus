# Workflows

> **Retired December 18, 2026.** This is historical engineering evidence, not an active development plan. [DARKSTAR-AUTO-01](https://github.com/scott-renny/darkstar-auto-01) owns the planned Kestra Core OSS successor; lab definitions and validation belong to [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs). Historical completion is not proof of current reliability. [Controlled n8n retirement](https://github.com/scott-renny/darkstar-auto-01/blob/main/docs/n8n-retirement.md) remains a gated live-system procedure; physical decommissioning is unverified.

Sanitized n8n workflow exports and module-specific documentation live here.

## Modules

- [01 — Cyber Intelligence](01-cyber-intelligence/) — historically complete
- `02-portfolio-evidence/` — historical plan (superseded)
- [03 — Certification Lifecycle](03-certification-lifecycle/) — historically complete
- `04-adaptive-learning/` — historical plan (superseded)
- `05-career-intelligence/` — historical plan (superseded)
- `06-documentation-adr/` — historical plan (superseded)
- `07-engineering-reporter/` — historical plan (superseded)
- `08-reliability-lab/` — historical plan (superseded)
- `09-digital-twin/` — historical plan (superseded)
- `10-gitops-recovery/` — historical plan (superseded)
- `11-command-center/` — historical plan (superseded)

## Publication Rule

Never commit a workflow export directly from production without inspecting and sanitizing it. Replace credentials, tokens, private URLs, internal addresses, personal identifiers, workflow/instance IDs, and sensitive sample data with documented placeholders. Public exports should be inactive by default.

