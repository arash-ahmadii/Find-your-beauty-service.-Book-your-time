# Environment and Deployment Baseline

**Status:** `DECIDED`  
**Related ADRs:** [ADR-010](../00-governance/decision-register.md#adr-010--docker-based-deployment), [ADR-011](../00-governance/decision-register.md#adr-011--separate-api-and-background-worker-runtime), [ADR-021](../00-governance/decision-register.md#adr-021--production-and-staging-logical-isolation)  
**Related:** [Backup and Disaster Recovery Baseline](backup-disaster-recovery-baseline.md) | [System Context](../01-technical-foundation/system-context.md)

## Required Environments

| Environment | Purpose | Data |
|-------------|---------|------|
| Local | Individual developer machines | Synthetic / seed data |
| Development | Shared integration testing | Synthetic; may use anonymised subsets |
| Staging | Pre-production validation, private beta | Anonymised or synthetic only |
| Production | Live platform | Real customer and provider data |

All four environments are `DECIDED` requirements.

## Environment Isolation Rules

| Rule | Status |
|------|--------|
| Staging and Production logically isolated | `DECIDED` |
| Separate databases per environment | `DECIDED` |
| Separate object storage buckets per environment | `DECIDED` |
| Separate credentials and secrets per environment | `DECIDED` |
| Production data never copied to staging without anonymisation | `DECIDED` |
| No production secrets in non-production environments | `DECIDED` |

## Docker-Based Deployment Direction

| Service | Container | Status |
|---------|-----------|--------|
| Core Backend API | Docker container | `DECIDED` |
| Background Worker | Docker container (separate from API) | `DECIDED` |
| PostgreSQL | Docker container or managed service | `DECIDED` |
| Redis | Docker container or managed service | `DECIDED` |
| Reverse proxy | Docker container | `OPEN_DECISION` — [OQ-TECH-016](../00-governance/open-questions.md#oq-tech-016--reverse-proxy-and-tls-termination) |

No Docker Compose files or Dockerfiles exist in foundation phase.

## Deployment Topology Diagram

```mermaid
flowchart TB
    subgraph internet [Internet]
        USERS[Customers / Providers]
        STAFF[Internal Staff]
    end

    subgraph edge [Edge Layer - OPEN_DECISION]
        RP[Reverse Proxy / TLS]
    end

    subgraph server [Server Environment - 6GB RAM / 6 CPU]
        subgraph containers [Docker Containers]
            API[Core Backend API]
            WK[Background Worker]
            PG[(PostgreSQL + PostGIS)]
            RD[(Redis)]
        end
        OC[Operations Console<br/>Next.js]
    end

    subgraph external [External Services - OPEN_DECISION]
        OS[(Object Storage)]
        SMS[SMS Provider]
        MAP[Map Provider]
    end

    USERS -->|HTTPS| RP
    STAFF -->|HTTPS| RP
    RP --> API
    RP --> OC
    OC -->|API calls| API
    API --> PG
    API --> RD
    API --> OS
    WK --> PG
    WK --> RD
    WK --> OS
    WK --> SMS
    API --> SMS
    USERS -.->|Map SDK| MAP
```

## Process Responsibilities

### API Process

- Serves REST JSON endpoints
- Enqueues background jobs
- Does not run scheduled cron or long-running job consumers
- Health check endpoint for load balancer / orchestrator

### Worker Process

- Consumes BullMQ queues
- Runs scheduled jobs
- Does not serve client HTTP traffic (health check only)
- Same codebase as API, different entry point

### PostgreSQL

- Primary data store
- PostGIS enabled
- Connection pooling between API and Worker
- Resource allocation significant on constrained server

### Redis

- Cache, rate limits, BullMQ backing
- Persistence configuration: `OPEN_DECISION` at implementation

### Object Storage

- External to application server
- S3-compatible API
- Provider: `OPEN_DECISION` — [OQ-TECH-013](../00-governance/open-questions.md#oq-tech-013--s3-compatible-object-storage-provider)

## Operations Console Deployment Relationship

| Attribute | Value |
|-----------|-------|
| Technology | Next.js |
| Role | API consumer only |
| Database access | None — all data via Core Backend API |
| Deployment location | `OPEN_DECISION` — [OQ-TECH-015](../00-governance/open-questions.md#oq-tech-015--operations-console-hosting-location) |
| Same server as API | Possible for constrained environment; not required |

## Open Infrastructure Decisions

| Topic | Open Question |
|-------|---------------|
| Reverse proxy | [OQ-TECH-016](../00-governance/open-questions.md#oq-tech-016--reverse-proxy-and-tls-termination) |
| Domain and certificate management | [OQ-TECH-003](../00-governance/open-questions.md#oq-tech-003--api-and-environment-domain-strategy) |
| Production hosting topology | [OQ-TECH-014](../00-governance/open-questions.md#oq-tech-014--production-hosting-topology) |
| Monitoring provider | [OQ-TECH-017](../00-governance/open-questions.md#oq-tech-017--application-and-infrastructure-monitoring) |

## Server Sizing Assumptions

### Current Available Server

| Resource | Value |
|----------|-------|
| RAM | 6 GB |
| CPU | 6 cores |
| Suitability | Development, staging, constrained private testing |
| Production at scale | `OUT_OF_SCOPE` for this server |

### Resource Allocation Concerns

| Service | Concern |
|---------|---------|
| PostgreSQL | Primary memory consumer |
| API + Worker | Node.js heap limits |
| Redis | Memory for queues and cache |
| Combined stack on single server | Tight for production traffic |

See [RISK-TECH-002](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-002--server-capacity-limits).

## Private Beta vs Public Production

| Phase | Environment | Server |
|-------|-------------|--------|
| Development and integration | Development | Current server |
| Private beta testing | Staging | Current server (constrained) |
| Public production launch | Production | Requires capacity planning — [OQ-TECH-014](../00-governance/open-questions.md#oq-tech-014--production-hosting-topology) |

Public production launch is `BLOCKER` for undefined production topology.

## Health Checks

| Service | Health Check |
|---------|-------------|
| API | HTTP `/health` (exact path at implementation) |
| Worker | HTTP `/health` + queue connectivity |
| PostgreSQL | Connection check from API/Worker |
| Redis | Connection check from API/Worker |

## Logs

| Rule | Detail |
|------|--------|
| Structured JSON logging | Recommended at implementation |
| Correlation ID | Propagated from API through Worker jobs |
| Log aggregation | `OPEN_DECISION` — [OQ-TECH-017](../00-governance/open-questions.md#oq-tech-017--application-and-infrastructure-monitoring) |
| No secrets or PII in logs | `DECIDED` |

## Monitoring

| Signal | Requirement |
|--------|-------------|
| API response time and error rate | Required before production |
| Worker queue depth and failure rate | Required before production |
| Database connection pool | Required |
| Disk and memory usage | Required on constrained server |
| Provider | `OPEN_DECISION` |

## Deployment Rollback Direction

| Rule | Detail |
|------|--------|
| Previous container image retained | `DECIDED` |
| Database migrations | Rollback strategy required per migration at implementation |
| Rollback trigger | Error rate threshold or manual decision |
| Blue-green or canary | `OPEN_DECISION` — likely single-server deploy for initial phase |

## Secret Rotation Direction

| Rule | Detail |
|------|--------|
| Database credentials rotatable | `DECIDED` |
| API keys for third-party providers rotatable | `DECIDED` |
| Session invalidation on major rotation | `ASSUMPTION` — confirm in identity domain |
| Rotation procedure documented | Required before production |

## Related Risks

- [RISK-TECH-002](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-002--server-capacity-limits)
- [RISK-TECH-012](../06-technical-risks-and-readiness/technical-risk-register.md#risk-tech-012--staging-and-production-contamination)
