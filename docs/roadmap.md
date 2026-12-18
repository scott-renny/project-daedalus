# Project Daedalus Roadmap

This roadmap is intentionally capability-driven. A module is marked complete only after it works, is tested, and is documented.

## Phase 0 — Foundation

- [x] Create public repository
- [x] Define project mission and architectural boundaries
- [x] Establish public-repository security policy
- [x] Define initial module roadmap
- [x] Establish n8n deployment baseline
- [x] Establish secrets/configuration conventions
- [x] Establish workflow export/sanitization process

## Phase 1 — Cybersecurity Intelligence Pipeline — Complete

- [x] Select trustworthy free sources
- [x] Schedule ingestion
- [x] Normalize records into a common schema
- [x] Deduplicate overlapping stories
- [x] Categorize stories
- [x] Rank relevance/importance
- [x] Generate concise summaries
- [x] Select Top 5/10 report content
- [x] Generate readable HTML email
- [x] Deliver report
- [x] Add execution/error handling
- [x] Publish a sanitized workflow export
- [x] Document and test the workflow

### Optional Module 01 Enhancements

- [ ] Archive privacy-safe intelligence history
- [ ] Add regression fixtures for scoring and transformation logic
- [ ] Add a rolling seven-day Threat Trend Radar
- [ ] Detect cross-source CVE and campaign confirmation

## Phase 2 — Certification Lifecycle Manager — Complete

- [x] Certification data model
- [x] Active / in-progress / planned states
- [x] Earned and expiry-date tracking
- [x] Vendor-specific renewal rules
- [x] CE/CEU requirements and progress
- [x] Renewal windows and urgency classification
- [x] Privacy-conscious source and notes metadata
- [x] Idempotent expiration reminders and delivery history
- [x] Authenticated certification record form
- [x] Dedicated PostgreSQL storage and least-privilege runtime access
- [x] Automated, restore-verified PostgreSQL backups
- [x] Failure-alert workflow
- [x] Synthetic end-to-end validation and test-data cleanup
- [x] Sanitized public documentation

## Phase 3 — Portfolio Evidence Engine

- [ ] Evidence schema
- [ ] Project/milestone ingestion
- [ ] Skill tagging
- [ ] Problem/solution capture
- [ ] Resume bullet generation
- [ ] Interview story generation
- [ ] Evidence links and provenance

## Phase 4 — Adaptive Learning Engine

- [ ] Learning objective model
- [ ] Quiz/performance ingestion
- [ ] Weak-domain analysis
- [ ] Study-priority scoring
- [ ] Daily/weekly learning plan output

## Phase 5 — Career Intelligence

- [ ] Relevant-market data ingestion
- [ ] Skill extraction/normalization
- [ ] Demand-frequency analysis
- [ ] Compare demand against evidence-backed skills
- [ ] Identify portfolio gaps
- [ ] Recommend high-value learning/project targets

## Phase 6 — Documentation & Engineering Reporting

- [ ] Architecture Decision Record workflow
- [ ] Documentation-drift detection
- [ ] Proposed documentation updates
- [ ] Weekly engineering report
- [ ] Cross-project milestone summary

## Phase 7 — Automation Reliability Lab

- [ ] Test-case schema
- [ ] Known-input / expected-output datasets
- [ ] Deterministic assertions
- [ ] AI evaluation metrics where appropriate
- [ ] Regression history
- [ ] Reliability scorecard

## Phase 8 — Technical Digital Twin

- [ ] Skill taxonomy
- [ ] Evidence-to-skill relationships
- [ ] Certification-to-skill relationships
- [ ] Project-to-skill relationships
- [ ] Job-requirement comparison
- [ ] Evidence-backed readiness scoring

## Phase 9 — Daedalus GitOps & Recovery

- [ ] Automated workflow export
- [ ] Secret/sensitive-data sanitization checks
- [ ] Version/change detection
- [ ] Git-backed history
- [ ] Recovery testing
- [ ] Tiered remediation controls

## Phase 10 — Daedalus Command Center

- [ ] Dashboard data API/model
- [ ] Cyber intelligence view
- [ ] Certification lifecycle view
- [ ] Career/skills view
- [ ] Learning view
- [ ] Portfolio evidence view
- [ ] Automation reliability view
- [ ] Responsive interface

## Future Integration — Project Hephaestus

- [ ] Define controlled task contract
- [ ] Daedalus identifies actionable engineering work
- [ ] Hephaestus prepares branch/PR through coding-agent workflow
- [ ] CI/tests/review gate changes
- [ ] Daedalus records outcome and evidence

## Conditional AI-assisted SOC integration (2026-12-17)

See the [DARKSTAR-LABS integration plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md). Existing intelligence ingestion and alert/test workflows are not a live SOC pipeline; preserve completed modules. Start with deterministic local Python and manual case notes, not a second intelligence or SIEM platform. n8n Community is source-available under the Sustainable Use License, [not OSI open source](https://github.com/n8n-io/n8n-docs/blob/main/docs/n8n-community-license/README.md); any new DARKSTAR infrastructure SOC workflow using it requires explicit GRC exception and exit plan. No exception granted, migration, workflow installation or AUTO-01 deployment claimed. The December 18 [AUTO-01 assessment](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) recommends Kestra Core OSS after commissioning rather than parallel stacks. Human approval for any consequential action; no model access to mutation credentials.

## December 18 greenfield planning

n8n remains in use until retirement; preserve existing modules, their records, needed data and recoverability. Prior planned capability phases remain historical planning material, not a mandate to build in n8n. Reassess by operational value for Kestra's greenfield work. First verify exact release/license, resource limits, private access, approval/denial, interrupted execution, idempotence and backup/restore. The owner created private DARKSTAR-AUTO-01 as successor and intends controlled n8n retirement. Existing workflows are not fully functioning according to the owner; preserve evidence/data and verify independent recovery and remaining dependencies before stopping service. No new runtime deployment or lab count; archive Daedalus only when retirement is accepted.
