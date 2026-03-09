# ADR-004: Modular Deployment Architecture

## Status
Accepted

## Context
Oshi must serve vastly different deployment contexts:
- A single-room clinic in rural Malawi with one nurse
- A district hospital in India with 200 beds
- A national health information exchange connecting thousands of facilities

A one-size-fits-all deployment is impossible.

## Decision
Oshi uses a **modular deployment model** with predefined deployment profiles that can be customized.

## Deployment Profiles

### Profile: Clinic Edge
```yaml
target: Rural clinic, 1-5 concurrent users
hardware: Raspberry Pi 4/5 or low-end x86
resources: 4GB RAM, 64GB storage
runtime: Docker Compose
database: SQLite or PostgreSQL (single instance)
modules:
  - ehr (core)
  - scheduling
  - offline-sync
  - patient-portal (optional)
networking: Offline-capable, periodic sync
```

### Profile: Health Center
```yaml
target: Community health center, 5-50 users
hardware: Standard server or small cloud VM
resources: 16GB RAM, 500GB storage
runtime: Docker Compose or lightweight K8s (k3s)
database: PostgreSQL (single instance)
modules:
  - ehr
  - scheduling
  - pharmacy
  - lab
  - billing
  - telehealth
  - offline-sync
networking: Persistent connection preferred, offline fallback
```

### Profile: Hospital
```yaml
target: District/regional hospital, 50-500 users
hardware: Server cluster or cloud
resources: 64GB+ RAM, 2TB+ storage
runtime: Kubernetes
database: PostgreSQL (HA with streaming replication)
modules: All clinical applications
extras:
  - imaging (PACS)
  - ai-engine
  - data-pipeline
  - interop-bus
networking: Persistent, multi-site connectivity
```

### Profile: National/Enterprise
```yaml
target: Health information exchange, 500+ facilities
hardware: Multi-region cloud or data center
resources: Horizontally scaled
runtime: Kubernetes (multi-cluster)
database: PostgreSQL (Citus or Aurora), Redis, Kafka
modules: Full stack + federation
extras:
  - multi-tenant management
  - analytics warehouse
  - population health
  - regulatory reporting
networking: High availability, disaster recovery
```

## Module Dependencies
```
Core (always required):
  ├── auth-service
  ├── fhir-server
  └── audit-log

Clinical (pick what you need):
  ├── ehr (depends: core)
  ├── scheduling (depends: core)
  ├── pharmacy (depends: core, ehr)
  ├── lab (depends: core, ehr)
  ├── imaging (depends: core, ehr)
  ├── billing (depends: core)
  ├── telehealth (depends: core)
  ├── patient-portal (depends: core)
  └── clinical-decision (depends: core, ehr)

Platform (as needed):
  ├── offline-sync (depends: core)
  ├── interop-bus (depends: core)
  ├── ai-engine (depends: core)
  └── data-pipeline (depends: core)
```

## Consequences
- Must maintain multiple deployment configurations
- Testing across all profiles is complex
- Module interfaces must be rigorously defined
- Enables adoption at any scale
