# ADR-0001: Define Daedalus as an Orchestration and Intelligence Platform

> **Retired December 18, 2026.** This is historical engineering evidence, not an active development plan. [DARKSTAR-AUTO-01](https://github.com/scott-renny/darkstar-auto-01) owns the planned Kestra Core OSS successor; lab definitions and validation belong to [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs). Historical completion is not proof of current reliability. [Controlled n8n retirement](https://github.com/scott-renny/darkstar-auto-01/blob/main/docs/n8n-retirement.md) remains a gated live-system procedure; physical decommissioning is unverified.


- **Status:** Historically accepted; superseded by retirement on 2026-12-18
- **Date:** 2026-08-15

## Context

The wider lab contains or plans multiple purpose-built systems for security monitoring, adversary simulation, networking, infrastructure, applications, and AI-assisted software engineering. n8n can technically duplicate parts of several of these systems, but doing so would create overlapping responsibilities, unnecessary complexity, and a weaker portfolio architecture.

## Decision

Project Daedalus will serve as the automation, orchestration, intelligence, lifecycle, evidence, and reporting layer.

It may consume data from specialist systems and invoke explicitly approved interfaces, but it will not become a replacement SIEM, network-monitoring platform, adversary-simulation engine, Kubernetes observability stack, or autonomous coding platform.

## Consequences

### Positive

- Clear system boundaries
- Less duplicated functionality
- Easier troubleshooting and ownership
- Stronger portfolio narrative
- Specialist tools remain responsible for the jobs they perform best
- Daedalus can evolve independently as an integration layer

### Trade-offs

- Some future capabilities require APIs or integration contracts between projects
- Daedalus cannot assume every system is directly controllable
- Cross-system workflows require careful authentication and least-privilege design
