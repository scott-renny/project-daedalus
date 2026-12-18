<div align="center">

# Project Daedalus
### Automation · Intelligence · Lifecycle Management

![status: retirement planned](https://img.shields.io/badge/status-retirement%20planned-d97706?style=flat-square)
![orchestration: n8n](https://img.shields.io/badge/orchestration-n8n-22d3ee?style=flat-square)

[Architecture](docs/architecture.md) · [License](LICENSE)

</div>

[Design Principles](#design-principles) · [Modules](#modules) · [High-Level Architecture](#high-level-architecture) · [Relationship to Other Systems](#relationship-to-other-systems) · [Repository Layout](#repository-layout) · [Current Milestone](#current-milestone)

---

> Personal Automation & Intelligence Engineering Platform


**Project status:** 🟡 Legacy service still in use; controlled retirement planned  
**Platform foundation (DAE-001):** 🟢 Complete  
**Module 01 (DAE-002):** 🟢 Cybersecurity Intelligence Pipeline complete  
**Module 03 (DAE-003):** 🟢 Certification Lifecycle Manager complete  
**Primary orchestration:** n8n  
**Repository:** Public portfolio and engineering documentation

Project Daedalus is a self-hosted automation and intelligence engineering platform designed to turn disconnected information, learning, engineering activity, and career evidence into useful automated systems.

Daedalus is intentionally **not** a replacement for specialist platforms such as SIEM, network monitoring, adversary simulation, Kubernetes observability, or the separate AI software-engineering system. Its role is orchestration, intelligence, lifecycle management, reporting, evidence, and automation governance.

## Design Principles

- Build real utility first; portfolio value follows from working systems.
- Do not duplicate capabilities that belong to specialist platforms.
- Keep credentials, secrets, private identifiers, internal addresses, and sensitive data out of Git.
- Clearly distinguish planned, in-development, and completed functionality.
- Prefer deterministic automation where possible and use AI where it adds measurable value.
- Test important workflows and retain human approval for consequential actions.
- Document architecture decisions and lessons learned as the platform evolves.

## Modules

| # | Module | Status | Purpose |
|---|---|---|---|
| 01 | Cybersecurity Intelligence Pipeline | 🟢 Complete | Aggregate, normalize, deduplicate, rank, summarize, and report cybersecurity intelligence. |
| 02 | Portfolio Evidence Engine | ⚪ Planned | Capture project accomplishments and convert them into evidence-backed portfolio and interview material. |
| 03 | Certification Lifecycle Manager | 🟢 Complete | Track certifications, issue/expiry dates, renewal requirements, CE/CEU progress, and deduplicated reminders. |
| 04 | Adaptive Learning Engine | ⚪ Planned | Use study performance and knowledge gaps to prioritize future learning. |
| 05 | Career Intelligence | ⚪ Planned | Analyze relevant job-market demand and compare requested skills with evidence-backed capabilities. |
| 06 | Documentation & ADR Engine | ⚪ Planned | Detect documentation drift and maintain architecture decision records and proposed documentation updates. |
| 07 | Engineering Reporter | ⚪ Planned | Produce periodic engineering summaries across projects and learning activity. |
| 08 | Automation Reliability Lab | ⚪ Planned | Regression-test important workflows using known inputs, expected outcomes, and reliability metrics. |
| 09 | Technical Digital Twin | ⚪ Planned | Maintain an evidence-backed graph of technical capabilities, projects, certifications, and demonstrated skills. |
| 10 | Daedalus GitOps & Recovery | ⚪ Planned | Version, sanitize, test, back up, and safely recover automation definitions. |
| 11 | Daedalus Command Center | ⚪ Planned | Unified interface for intelligence, certifications, career readiness, evidence, learning, and automation health. |

## High-Level Architecture

```text
External / Internal Sources
          |
          v
       [ n8n ]
          |
   +------+------+----------------+
   |             |                |
   v             v                v
Ingestion   Transformation   Orchestration
   |             |                |
   +-------------+----------------+
                 |
                 v
        Structured Data Layer
                 |
     +-----------+-----------+
     |           |           |
     v           v           v
 Intelligence  Evidence   Reporting
     |           |           |
     +-----------+-----------+
                 |
                 v
        Daedalus Command Center
```

## Relationship to Other Systems

Daedalus consumes outputs and coordinates workflows around specialist systems rather than replacing them. Security telemetry remains with the SIEM; adversary simulation remains with Project Ares; network-specific functionality remains with its dedicated systems; Kubernetes remains responsible for workload orchestration; and autonomous software engineering will remain a separate project that Daedalus may later request work from through controlled interfaces.

## Repository Layout

```text
project-daedalus/
├── README.md
├── SECURITY.md
├── docs/
│   ├── architecture.md
│   ├── roadmap.md
│   └── adr/
├── workflows/
│   ├── README.md
│   ├── 01-cyber-intelligence/
│   │   ├── README.md
│   │   └── DAE-002-01-cyber-intelligence-daily.sanitized.json
│   └── 03-certification-lifecycle/
│       └── README.md
├── schemas/
│   └── README.md
├── tests/
│   └── README.md
└── examples/
    └── README.md
```

Workflow exports will only be committed after review for credentials, tokens, internal addresses, personal information, and other sensitive values.

## Current Milestone

### DAE-001 — Secure n8n Platform Foundation — 🟢 Complete

The secure self-hosted n8n foundation is established, including HTTPS and reverse-proxy protection, restricted network access, persistent storage, secure encryption-key handling, automated integrity-checked backups, and a documented security baseline.

### DAE-002 — Module 01: Cybersecurity Intelligence Pipeline — 🟢 Complete

Cyber Intelligence Daily v1 is implemented, tested, scheduled, and documented. It ingests eight trusted RSS/API sources, normalizes and filters records, removes duplicates across current and previous executions, applies deterministic priority scoring, selects the Top 10 stories, generates a portfolio-quality HTML briefing, delivers it through Gmail SMTP, and routes failures to a companion alert workflow. A sanitized, inactive-by-default workflow export and implementation guide are published in this repository.

### DAE-003 — Module 03: Certification Lifecycle Manager — 🟢 Complete

The Certification Lifecycle Manager is implemented, tested, and documented. It stores lifecycle records in a private PostgreSQL service, calculates renewal status and continuing-education progress, accepts authenticated record submissions, sends idempotent HTML reminders, records delivery outcomes, and routes workflow failures to a companion alert workflow. Least-privilege database access, restore-verified backups, synthetic validation, and removal of test data were verified before the module was closed. Real certification records and private infrastructure details remain outside this repository.

## Portfolio Objectives

Daedalus is intended to demonstrate practical experience with workflow orchestration, APIs, webhooks, JSON/data transformation, scheduling, databases, authentication, secrets handling, AI-assisted processing, deterministic controls, testing, Git/GitHub, documentation, observability, reporting, and secure automation design.

## Project Status Legend

- ⚪ **Planned** — documented but not implemented.
- 🟡 **In Development** — actively being designed or built.
- 🟢 **Complete** — implemented, tested, and documented.
- 🔴 **Blocked** — cannot progress until a documented dependency is resolved.

## License

No license has been selected yet. Until one is added, normal copyright restrictions apply.

## December 18 automation direction

The existing n8n service remains in use until deliberately retired. The owner reports automations are not fully functioning; historical milestone completion is retained, not current reliability evidence. A separate [AUTO-01 assessment](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) recommends Kestra Core OSS for newly designed automation workflows after DARKSTAR commissioning. Existing n8n is source-available, not OSI FOSS; no new infrastructure SOC use or exception approved. Greenfield work does not require reproducing every previous workflow, but preserve useful records, verify recovery and operational dependencies before service retirement. DARKSTAR-AUTO-01 is now established as the private successor repository for greenfield Kestra workflows. The owner intends to retire n8n and archive this repository after needed data, workflow dispositions, dependent services and recovery are verified. Hardware has not been acquired and Kestra is not deployed. No migration, retirement, Kestra installation or AI SOC implementation is claimed. BISHOP is in owner-led development and has no repository or deployed integration; the planned AI SOC advisory reporting boundary is documented in [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md).
