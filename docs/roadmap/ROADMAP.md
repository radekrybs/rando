# Oshi.network Implementation Roadmap

## Overview

The roadmap is organized into 6 phases over approximately 3 years. Each phase builds on the previous one and delivers usable, deployable components.

```
Phase 0        Phase 1         Phase 2          Phase 3         Phase 4         Phase 5
Foundation     Core Platform   Clinical Apps    Devices &       Scale &         Ecosystem
                                                Facilities      Enterprise
├──────────┤  ├───────────┤  ├────────────┤   ├───────────┤  ├───────────┤  ├──────────┤
Months 1-3    Months 4-9     Months 10-18     Months 19-24   Months 25-30   Months 31-36
```

---

## Phase 0: Foundation (Months 1-3)

**Goal:** Establish project infrastructure, standards, governance, and a working development environment.

### Deliverables

- [x] Project repository with full directory structure
- [x] Apache 2.0 license
- [x] Architecture documentation and ADRs
- [x] Governance charter and working group definitions
- [x] Contributing guidelines and code of conduct
- [x] Security policy
- [ ] FHIR profiles for core resources (Patient, Practitioner, Organization, Encounter, Observation, Condition, MedicationRequest)
- [ ] OpenAPI contracts for platform services
- [ ] Development environment (Docker Compose) that starts all platform services
- [ ] CI/CD pipeline (GitHub Actions) with linting, testing, FHIR validation
- [ ] Project website (oshi.network) with documentation
- [ ] Community channels (Discussions, chat)
- [ ] Initial working group formation

### Key Decisions
- Finalize FHIR server technology (HAPI FHIR vs. custom)
- Select frontend framework (React/Next.js vs. alternatives)
- Define reference data sets (ICD-10, SNOMED CT subsets, LOINC)

---

## Phase 1: Core Platform (Months 4-9)

**Goal:** Deliver a working platform with FHIR server, auth, and basic EHR that can be deployed in a single clinic.

### 1.1 FHIR Server (Months 4-6)
- [ ] FHIR R4 server with full CRUD
- [ ] Custom search parameters for Oshi profiles
- [ ] Transaction bundle support
- [ ] FHIR validation on write
- [ ] PostgreSQL storage backend
- [ ] Bulk data operations ($export)
- [ ] Subscription support (real-time)
- [ ] Conformance testing suite (Touchstone or custom)

### 1.2 Auth Service (Months 4-6)
- [ ] Keycloak deployment with Oshi configuration
- [ ] SMART on FHIR launch (standalone and EHR launch)
- [ ] Healthcare-specific RBAC roles (physician, nurse, admin, patient, etc.)
- [ ] Multi-factor authentication
- [ ] Patient consent management (basic)

### 1.3 Infrastructure (Months 4-6)
- [ ] Docker Compose deployment (clinic profile)
- [ ] Helm charts for Kubernetes deployment
- [ ] Prometheus + Grafana monitoring
- [ ] Automated backup and restore
- [ ] Basic logging and audit trail

### 1.4 EHR Core (Months 6-9)
- [ ] Patient registration and demographics
- [ ] Patient search (name, ID, DOB)
- [ ] Encounter creation and management
- [ ] Clinical note entry (structured + free text)
- [ ] Problem list management
- [ ] Medication list
- [ ] Allergy recording
- [ ] Vital signs entry and display
- [ ] Basic results viewing
- [ ] Patient summary / chart overview
- [ ] Print patient summary

### Milestone: First Clinic Deployment
> A single clinic can deploy Oshi with FHIR server, auth, and basic EHR to manage patient visits.

---

## Phase 2: Clinical Applications (Months 10-18)

**Goal:** Expand clinical functionality to cover a complete health center's needs.

### 2.1 EHR Advanced (Months 10-12)
- [ ] Order entry (lab, imaging, medications)
- [ ] Results management with trending
- [ ] Referral management
- [ ] Care plans
- [ ] Growth charts and immunization tracking
- [ ] Clinical templates (customizable per specialty)
- [ ] Document management (scanned documents, PDFs)

### 2.2 Scheduling (Months 10-12)
- [ ] Provider schedule management
- [ ] Appointment booking
- [ ] Appointment reminders (SMS, email)
- [ ] Resource scheduling (rooms, equipment)
- [ ] Patient self-scheduling (basic)

### 2.3 Pharmacy (Months 12-14)
- [ ] Prescription management
- [ ] Drug interaction checking
- [ ] Formulary management
- [ ] Inventory management
- [ ] Dispensing workflow
- [ ] Controlled substance tracking

### 2.4 Lab (Months 12-14)
- [ ] Test catalog
- [ ] Order management
- [ ] Result entry (manual)
- [ ] Quality control (basic)
- [ ] Critical value alerting
- [ ] Instrument interfaces (common analyzers)

### 2.5 Telehealth (Months 14-16)
- [ ] WebRTC video consultations
- [ ] Secure messaging
- [ ] Virtual waiting room
- [ ] Low-bandwidth mode
- [ ] Visit documentation integration with EHR

### 2.6 Patient Portal (Months 14-16)
- [ ] View own medical records
- [ ] Appointment booking
- [ ] Secure messaging with care team
- [ ] Medication list and refill requests
- [ ] Multi-language support

### 2.7 Billing (Months 16-18)
- [ ] Charge capture from clinical workflows
- [ ] ICD-10 / CPT coding
- [ ] Basic claim generation
- [ ] Payment recording
- [ ] Patient billing statements
- [ ] Country-specific adapter framework

### 2.8 Offline Sync Engine (Months 10-14)
- [ ] CRDT engine implementation
- [ ] Delta sync protocol
- [ ] Priority queue (clinical urgency)
- [ ] Conflict resolution UI
- [ ] Bandwidth monitoring and adaptation
- [ ] Mesh sync (device-to-device)

### 2.9 Interoperability Bus (Months 14-18)
- [ ] HL7v2 → FHIR translation (ADT, ORM, ORU messages)
- [ ] CCDA import/export
- [ ] IHE PIX/PDQ (patient identity)
- [ ] Adapter framework for custom integrations

### Milestone: Health Center Deployment
> A community health center can run Oshi for all clinical workflows including EHR, scheduling, pharmacy, lab, and billing.

---

## Phase 3: Devices & Facilities (Months 19-24)

**Goal:** Deliver first open source device designs and facility blueprints. Expand imaging and AI capabilities.

### 3.1 Medical Devices (Months 19-24)
- [ ] Vital signs monitor: Design, prototype, firmware, FHIR integration
- [ ] Point-of-care lab reader: Lateral flow reader with ML interpretation
- [ ] Device gateway: BLE/WiFi device data → FHIR Observations
- [ ] Firmware libraries: HAL, BLE health profiles, FHIR-lite, OTA updates
- [ ] Certification templates: FDA 510(k) and CE marking document templates

### 3.2 Facility Designs (Months 19-24)
- [ ] Small clinic design: Architectural plans, electrical, plumbing, IT
- [ ] Medium clinic design: Multi-room health center
- [ ] Modular/container clinic: Rapidly deployable design
- [ ] Infrastructure specs: Solar power, networking, water systems
- [ ] Bill of materials with cost estimates for each design
- [ ] Construction guides

### 3.3 Imaging (Months 19-22)
- [ ] OHIF-based DICOM viewer integration
- [ ] DICOM worklist management
- [ ] Structured radiology reporting
- [ ] Image storage (MinIO/S3 backend)
- [ ] Basic AI detection overlay framework

### 3.4 AI/ML Engine (Months 20-24)
- [ ] Model serving infrastructure (ONNX Runtime)
- [ ] Clinical NLP: Note summarization, entity extraction
- [ ] Risk prediction: Deterioration, readmission scoring
- [ ] Image analysis: Chest X-ray screening (TB, pneumonia)
- [ ] Model registry and versioning
- [ ] Explainability framework

### 3.5 Clinical Decision Support (Months 22-24)
- [ ] CDS Hooks implementation
- [ ] Drug interaction alerts
- [ ] Preventive care reminders
- [ ] Clinical risk calculators
- [ ] Alert fatigue management

### Milestone: Integrated Deployment with Devices
> A clinic deployment includes Oshi devices sending data directly into the EHR, running in a facility built from Oshi blueprints.

---

## Phase 4: Scale & Enterprise (Months 25-30)

**Goal:** Enable multi-facility, multi-tenant, and national-scale deployments.

### 4.1 Multi-Facility Management
- [ ] Facility registry and hierarchy
- [ ] Cross-facility patient matching
- [ ] Data sharing policies between facilities
- [ ] Centralized reporting and dashboards
- [ ] Shared formulary and catalog management

### 4.2 Data Pipeline & Analytics
- [ ] Population health analytics
- [ ] Epidemiological surveillance dashboards
- [ ] Data quality monitoring
- [ ] Research data export (de-identified)
- [ ] Regulatory reporting framework

### 4.3 Advanced Interoperability
- [ ] IHE XDS.b (document sharing)
- [ ] FHIR Bulk Data for population analytics
- [ ] National health ID integration framework
- [ ] Insurance/payer integration
- [ ] Public health reporting (notifiable diseases)

### 4.4 Enterprise Features
- [ ] Multi-tenant architecture
- [ ] Horizontal scaling (database sharding, read replicas)
- [ ] Disaster recovery and high availability
- [ ] Performance optimization (caching, CDN)
- [ ] SLA monitoring

### 4.5 Advanced Devices
- [ ] Portable ultrasound: Design and prototype
- [ ] Smart infusion pump: Design, safety firmware
- [ ] Additional POC diagnostics
- [ ] Device fleet management

### Milestone: National Pilot
> A national health system can pilot Oshi across multiple facilities with centralized management, analytics, and interoperability.

---

## Phase 5: Ecosystem (Months 31-36)

**Goal:** Build a sustainable ecosystem of contributors, commercial partners, and deploying organizations.

### 5.1 Commercial Ecosystem
- [ ] Marketplace for commercial extensions and plugins
- [ ] Partner certification program
- [ ] Reference implementation for commercial hosting (SaaS template)
- [ ] Enterprise support framework
- [ ] Training and certification materials

### 5.2 Advanced Clinical
- [ ] Specialty-specific modules (oncology, maternal health, mental health, etc.)
- [ ] Clinical trial management integration
- [ ] Genomics data integration
- [ ] Advanced clinical pathways engine
- [ ] Cross-border health record exchange

### 5.3 Advanced Facilities
- [ ] District hospital design
- [ ] Regional hospital design
- [ ] Diagnostic laboratory design
- [ ] Renewable energy integration guides
- [ ] Water and sanitation systems

### 5.4 Community & Sustainability
- [ ] Oshi Foundation establishment
- [ ] Annual conference
- [ ] Regional ambassador program
- [ ] University curriculum integration
- [ ] Bug bounty program
- [ ] Long-term funding model

### Milestone: Self-Sustaining Ecosystem
> Oshi has active deployments across multiple countries, a growing commercial ecosystem, and a self-sustaining governance and funding model.

---

## Success Metrics

| Metric | Phase 1 | Phase 3 | Phase 5 |
|---|---|---|---|
| GitHub stars | 1,000 | 10,000 | 50,000+ |
| Active contributors | 20 | 100 | 500+ |
| Deployed clinics | 5 (pilot) | 50 | 500+ |
| Countries with deployments | 2 | 10 | 30+ |
| Commercial partners | 0 | 5 | 25+ |
| FHIR conformance score | 80% | 95% | 99% |

## How to Contribute to the Roadmap

The roadmap is a living document. To propose changes:

1. Open a GitHub Discussion with the `roadmap` label
2. Describe what you want to add, change, or reprioritize
3. Include rationale and impact assessment
4. The Steering Committee reviews roadmap changes quarterly
