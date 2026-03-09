# Oshi.network System Design

## Design Philosophy

Oshi is designed as a **layered, modular healthcare stack** where each layer can be adopted independently. The architecture follows these principles:

1. **Loose coupling**: Services communicate via well-defined APIs and events
2. **High cohesion**: Each module owns its domain completely
3. **Offline-first**: Every component must function without constant connectivity
4. **Standards-native**: Healthcare standards (FHIR, DICOM, HL7v2) are first-class, not adapters
5. **Multi-tenant**: A single deployment can serve multiple facilities/organizations

## System Context

```
                    ┌──────────────────┐
                    │   Patients       │
                    │   (Portal/App)   │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │   API Gateway    │
                    │   (Kong/Envoy)   │
                    └────────┬─────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
   ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
   │  Clinical   │   │  Platform   │   │   Admin     │
   │  Apps       │   │  Services   │   │   Services  │
   │  (EHR,Tele) │   │  (FHIR,AI) │   │  (Billing)  │
   └──────┬──────┘   └──────┬──────┘   └──────┬──────┘
          │                  │                  │
          └──────────────────┼──────────────────┘
                             │
                    ┌────────▼─────────┐
                    │  Event Bus       │
                    │  (NATS/Kafka)    │
                    └────────┬─────────┘
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
   ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
   │  PostgreSQL │   │  Object     │   │  Search     │
   │  (Primary)  │   │  Storage    │   │  (OpenSrch) │
   └─────────────┘   └─────────────┘   └─────────────┘
```

## Layer Details

### Layer 0: Standards & Specifications

The foundation. All other layers reference these shared definitions.

- **FHIR Profiles**: Custom StructureDefinitions, ValueSets, and CapabilityStatements
- **OpenEHR Archetypes**: Clinical data modeling for complex clinical concepts
- **API Contracts**: OpenAPI 3.1 specs for every service endpoint
- **Security Policies**: Authentication flows, encryption standards, audit requirements
- **Data Models**: Canonical schemas that map to both FHIR and relational storage

### Layer 1: Infrastructure

Deployment and operations tooling.

| Component | Technology Choice | Rationale |
|---|---|---|
| Container orchestration | Kubernetes / Docker Compose | K8s for scale; Compose for small clinics |
| Database | PostgreSQL 16+ | JSONB for FHIR resources; proven reliability |
| Message queue | NATS / Apache Kafka | NATS for lightweight; Kafka for high-volume |
| Object storage | MinIO / S3-compatible | Medical images, documents |
| Search | OpenSearch | Full-text clinical search |
| Monitoring | Prometheus + Grafana | Observability stack |
| CI/CD | GitHub Actions + ArgoCD | GitOps deployment model |
| Offline sync | Custom CRDT engine | Conflict-free sync for disconnected clinics |

### Layer 2: Platform Services

Shared services consumed by all applications.

#### FHIR Server
- Full FHIR R4 and R5 support
- Custom search parameters for Oshi profiles
- Bulk data operations ($export, $import)
- Subscriptions for real-time notifications
- **Tech**: Java (HAPI FHIR) or Rust (custom) — see ADR-002

#### Auth Service
- OAuth 2.0 + OpenID Connect
- SMART on FHIR launch framework
- Role-based and attribute-based access control (RBAC + ABAC)
- Multi-factor authentication
- Patient consent management
- **Tech**: Keycloak with custom SMART on FHIR plugin

#### Data Pipeline
- ETL from legacy systems (HL7v2, CSV, custom)
- Real-time streaming analytics
- Population health aggregation
- Research data anonymization
- **Tech**: Apache Kafka + Apache Flink / dbt

#### AI/ML Engine
- Clinical decision support inference
- Medical image analysis
- NLP for clinical notes
- Risk prediction models
- **Tech**: Python/FastAPI with ONNX runtime, MLflow

#### Interoperability Bus
- HL7v2 ↔ FHIR translation
- DICOM integration
- IHE profile implementation (XDS, PIX, PDQ)
- External system connectors
- **Tech**: Apache Camel or custom Rust engine

#### Offline Sync
- CRDT-based conflict resolution
- Delta sync for bandwidth optimization
- Priority queuing (critical data syncs first)
- Encryption at rest and in transit
- **Tech**: Custom engine inspired by Automerge/Yjs

### Layer 3: Clinical Applications

User-facing applications built on platform services.

Each application follows a consistent architecture:
- **Frontend**: React/Next.js or Flutter (mobile)
- **Backend-for-Frontend (BFF)**: Thin API layer
- **Domain logic**: Communicates with platform services via FHIR and events

Applications include:
- **EHR**: Patient charts, clinical documentation, orders, results
- **Telehealth**: WebRTC video, async messaging, remote monitoring
- **Pharmacy**: Medication management, dispensing, drug interaction checks
- **Lab**: Order management, result entry, quality control
- **Imaging**: DICOM viewer, worklist, reporting (OHIF-based)
- **Scheduling**: Appointment booking, resource management, waitlists
- **Billing**: Claims processing, coding (ICD-10, CPT), revenue cycle
- **Patient Portal**: Self-service scheduling, results, messaging, education
- **Clinical Decision Support**: CDS Hooks, alerts, care pathways

### Layer 4: Medical Devices

Open source hardware and firmware designs.

Each device includes:
- Mechanical/electrical design files (KiCad, FreeCAD)
- Firmware source code (C/Rust)
- Calibration procedures
- Testing protocols
- Regulatory documentation templates (FDA 510(k), CE marking)
- FHIR Device and Observation resource mappings

### Layer 5: Facility Designs

Physical infrastructure blueprints.

Each facility design includes:
- Architectural drawings (IFC/BIM format)
- Electrical and plumbing plans
- IT infrastructure layout
- Equipment placement
- Workflow diagrams
- Bill of materials with cost estimates
- Construction guides

## Cross-Cutting Concerns

### Security Architecture

```
┌─────────────────────────────────────────────┐
│                Zero Trust Model              │
├─────────────────────────────────────────────┤
│  Identity    │ OAuth 2.0 + SMART on FHIR    │
│  Network     │ mTLS between all services     │
│  Data        │ AES-256 at rest, TLS 1.3 in  │
│              │ transit, field-level encrypt   │
│  Application │ Input validation, OWASP top 10│
│  Audit       │ Immutable audit log, ATNA     │
│  Consent     │ Patient consent engine         │
└─────────────────────────────────────────────┘
```

### Deployment Models

| Model | Target | Components |
|---|---|---|
| **Edge** | Rural clinic, 1-5 users | Single server, Docker Compose, SQLite/PG |
| **Standard** | District hospital, 10-100 users | Small K8s cluster, full PG |
| **Enterprise** | Regional/National, 100+ users | Multi-node K8s, HA everything |
| **Cloud** | SaaS offering | Managed K8s, cloud-native services |

### Data Flow

1. **Clinical data entry** → BFF → FHIR Server → PostgreSQL
2. **FHIR Server** → Event Bus → Subscribed services (AI, analytics, sync)
3. **Offline clinic** → Local CRDT store → Sync engine → Central FHIR Server
4. **Medical device** → Device gateway → FHIR Observation → Event Bus
5. **External system** → Interop Bus → FHIR translation → FHIR Server

## Technology Stack Summary

| Layer | Primary Languages | Key Frameworks |
|---|---|---|
| Frontend | TypeScript | React, Next.js, Flutter |
| BFF/API | TypeScript, Python | Express, FastAPI |
| Platform Services | Java, Rust, Python | HAPI FHIR, Actix, FastAPI |
| Infrastructure | Go, HCL | Terraform, Kubernetes |
| Firmware | C, Rust | Zephyr RTOS, Embassy |
| Data/ML | Python | PyTorch, ONNX, dbt |
