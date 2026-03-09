# Layers 1-2: Platform (Infrastructure & Services)

The platform layer provides the shared infrastructure and services that all clinical applications depend on. It handles deployment, data persistence, identity, interoperability, and intelligence.

## Modules

### `infra/` — Deployment Infrastructure
Deployment configurations for all Oshi deployment profiles.

- **Docker Compose**: Single-machine deployments (clinics, dev environments)
- **Helm Charts**: Kubernetes deployments (hospitals, national systems)
- **Terraform**: Cloud infrastructure provisioning (AWS, GCP, Azure, bare metal)
- **Monitoring**: Prometheus, Grafana dashboards, alerting rules
- **CI/CD**: GitHub Actions workflows, ArgoCD application definitions

### `fhir-server/` — FHIR Data Server
The central clinical data store implementing HL7 FHIR R4/R5.

**Capabilities:**
- Full CRUD on all FHIR resource types
- Advanced search with custom search parameters
- Bulk Data Access ($export, $import)
- FHIR Subscriptions (real-time event notification)
- Transaction bundles (atomic multi-resource operations)
- Versioned resources with full history

**Tech options (see ADR-002):**
- Option A: HAPI FHIR (Java) — battle-tested, full spec compliance
- Option B: Custom Rust implementation — performance, smaller footprint

### `auth-service/` — Identity & Access Management
Authentication, authorization, and consent management.

**Capabilities:**
- OAuth 2.0 / OpenID Connect provider
- SMART on FHIR launch framework
- Role-Based Access Control (RBAC) with healthcare-specific roles
- Attribute-Based Access Control (ABAC) for fine-grained permissions
- Multi-factor authentication (TOTP, WebAuthn, SMS)
- Patient consent management (granular data sharing controls)
- Session management and single sign-on across Oshi apps

**Tech:** Keycloak with custom extensions for SMART on FHIR

### `data-pipeline/` — Data Processing & Analytics
ETL, streaming, and analytics infrastructure.

**Capabilities:**
- Legacy data import (HL7v2, CSV, flat files, proprietary formats)
- Real-time event streaming and processing
- Data warehouse for population health analytics
- Research data anonymization / de-identification (Safe Harbor, Expert Determination)
- Regulatory reporting aggregation
- Data quality monitoring

**Tech:** Apache Kafka + Apache Flink (streaming), dbt (transformation), Apache Superset (visualization)

### `ai-engine/` — Clinical AI/ML
Machine learning inference and model management.

**Capabilities:**
- Clinical decision support model serving
- Medical image analysis (radiology, pathology, dermatology)
- Clinical NLP (note summarization, entity extraction, coding suggestion)
- Risk prediction (readmission, deterioration, sepsis)
- Model registry and versioning
- Bias monitoring and fairness metrics
- Explainability (SHAP, attention visualization)

**Tech:** Python/FastAPI, ONNX Runtime, MLflow, PyTorch

**Safety:** All AI outputs are advisory. No autonomous clinical actions. Human-in-the-loop required.

### `interop-bus/` — Interoperability Engine
Integration with external systems and standards translation.

**Capabilities:**
- HL7v2 → FHIR bidirectional translation
- DICOM worklist and image routing
- IHE profile implementation (XDS.b, PIX/PDQ, ATNA, CT)
- CCDA/CDA import and export
- Custom adapter framework for country-specific systems
- Message routing, transformation, and orchestration

**Tech:** Apache Camel or custom Rust engine with pluggable adapters

### `offline-sync/` — Offline-First Sync Engine
Enables full operation without internet connectivity.

**Capabilities:**
- CRDT-based conflict-free data merging
- Delta synchronization (bandwidth optimization)
- Priority-based sync queue (clinical urgency)
- Peer-to-peer mesh sync (device-to-device without internet)
- Encryption for all stored and in-transit sync data
- Sync status monitoring and conflict resolution UI

**Tech:** Custom engine (Rust) inspired by Automerge/Yjs patterns

## Development Setup

```bash
# Start the full platform locally
cd platform/infra
docker compose -f docker-compose.dev.yml up

# Run platform tests
./scripts/test-platform.sh

# Generate API clients from contracts
./scripts/generate-clients.sh
```

## API Documentation

Each service exposes its API docs at `/api/docs` (Swagger UI) when running in development mode. Production deployments serve only the API endpoints.
