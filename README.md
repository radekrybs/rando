# Oshi.network — Open Source Health Intelligence Network

> Building the world's first standardized, modular, open source global healthcare technology stack.

## Why Oshi Exists

Healthcare technology is fragmented, proprietary, and prohibitively expensive. A clinic in rural Kenya uses completely different systems than one in Berlin, not because the medical needs differ, but because vendor lock-in and closed ecosystems make interoperability impossible. The result: **billions of people lack access to modern healthcare infrastructure**, not because the knowledge doesn't exist, but because the technology is locked behind paywalls.

**Oshi changes this.** We provide open source blueprints for the *entire* healthcare technology stack — from the software that runs a clinic, to the medical devices inside it, to the physical building designs themselves.

## Core Principles

| Principle | What It Means |
|---|---|
| **Open by Default** | Every component is open source under Apache 2.0. Anyone can use, modify, and distribute. |
| **Commercially Friendly** | Private companies can build commercial products on top of Oshi. Enterprise adoption drives sustainability. |
| **Modular Architecture** | Use what you need. A rural clinic can deploy a subset; a national health system can deploy everything. |
| **Standards First** | HL7 FHIR, DICOM, IHE profiles, OpenEHR — we don't reinvent; we implement and extend. |
| **Security & Privacy** | Zero-trust architecture, end-to-end encryption, HIPAA/GDPR-aligned by design. |
| **Global From Day One** | i18n, multi-language, offline-first, low-bandwidth capable. Works everywhere. |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        OSHI STACK LAYERS                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  LAYER 5: FACILITY DESIGNS                                    │  │
│  │  Hospital blueprints · Clinic designs · Lab layouts           │  │
│  │  Modular building systems · Infrastructure specs              │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  LAYER 4: MEDICAL DEVICES                                     │  │
│  │  Open source device designs · Firmware · Calibration          │  │
│  │  Device integration protocols · Safety certification guides   │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  LAYER 3: CLINICAL APPLICATIONS                               │  │
│  │  EHR · Telehealth · Pharmacy · Lab · Imaging · Scheduling    │  │
│  │  Billing · Patient portal · Clinical decision support         │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  LAYER 2: PLATFORM SERVICES                                   │  │
│  │  FHIR server · Auth/IAM · Data pipeline · AI/ML engine       │  │
│  │  Interoperability bus · Notification service · Audit log      │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  LAYER 1: INFRASTRUCTURE                                      │  │
│  │  Deployment (K8s/Docker) · Databases · Message queues         │  │
│  │  Monitoring · CI/CD · Offline sync · Edge computing           │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  LAYER 0: STANDARDS & SPECIFICATIONS                          │  │
│  │  HL7 FHIR profiles · OpenEHR archetypes · DICOM conformance  │  │
│  │  Security policies · Data models · API contracts              │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Repository Structure

```
oshi-network/
├── docs/                          # Architecture, ADRs, guides
│   ├── architecture/              # System design documents
│   ├── adr/                       # Architecture Decision Records
│   ├── guides/                    # Implementation & deployment guides
│   └── roadmap/                   # Phased rollout plan
├── standards/                     # Layer 0: Specs & data models
│   ├── fhir-profiles/             # Custom FHIR resource profiles
│   ├── openehr-archetypes/        # Clinical archetypes
│   ├── api-contracts/             # OpenAPI / AsyncAPI specs
│   ├── security-policies/         # Security & compliance frameworks
│   └── data-models/               # Canonical data schemas
├── platform/                      # Layer 1-2: Infrastructure & services
│   ├── infra/                     # Terraform, Helm, Docker configs
│   ├── fhir-server/               # FHIR R4/R5 server implementation
│   ├── auth-service/              # OAuth2/OIDC identity provider
│   ├── data-pipeline/             # ETL, streaming, analytics
│   ├── ai-engine/                 # Clinical AI/ML service
│   ├── interop-bus/               # Integration engine (Mirth-like)
│   └── offline-sync/              # CRDTs & offline-first sync
├── apps/                          # Layer 3: Clinical applications
│   ├── ehr/                       # Electronic Health Records
│   ├── telehealth/                # Video + async telemedicine
│   ├── pharmacy/                  # Pharmacy management
│   ├── lab/                       # Laboratory information system
│   ├── imaging/                   # PACS & imaging viewer
│   ├── scheduling/                # Appointment & resource scheduling
│   ├── billing/                   # Claims & billing engine
│   ├── patient-portal/            # Patient-facing app
│   └── clinical-decision/         # CDS Hooks & alerts
├── devices/                       # Layer 4: Medical device designs
│   ├── vital-signs-monitor/       # SpO2, HR, BP, Temp
│   ├── portable-ultrasound/       # Low-cost ultrasound
│   ├── point-of-care-lab/         # POC diagnostic devices
│   ├── infusion-pump/             # Open source infusion pump
│   ├── firmware/                  # Shared firmware libraries
│   └── certification-guides/      # Regulatory pathway docs
├── facilities/                    # Layer 5: Physical designs
│   ├── clinic-small/              # 1-5 room clinic (rural)
│   ├── clinic-medium/             # Community health center
│   ├── hospital-district/         # District-level hospital
│   ├── hospital-regional/         # Regional/tertiary hospital
│   ├── lab-diagnostic/            # Standalone diagnostic lab
│   ├── modular-building/          # Prefab/container-based units
│   └── infrastructure-specs/      # Power, water, HVAC, IT
├── governance/                    # Project governance
│   ├── CHARTER.md
│   ├── STEERING_COMMITTEE.md
│   └── WORKING_GROUPS.md
├── LICENSE                        # Apache 2.0
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── SECURITY.md
```

## Quick Start

Oshi is designed to be deployed incrementally. Start with what you need:

### Smallest Deployment: Single Clinic
```bash
# Deploy the core platform + EHR for a single clinic
docker compose -f platform/infra/docker-compose.clinic.yml up
```

### Medium Deployment: Health Network
```bash
# Deploy with interoperability and multiple facilities
helm install oshi-network platform/infra/helm/oshi-network/
```

### Full Deployment: National Health System
```bash
# Full stack with HA, multi-region, analytics
helm install oshi-full platform/infra/helm/oshi-full/
```

## Licensing Strategy

Oshi uses the **Apache License 2.0** — deliberately chosen to maximize adoption:

- **Individuals & NGOs**: Use everything for free, forever
- **Governments**: Deploy nationally with no licensing costs
- **Companies**: Build commercial products on top — this is encouraged
- **Dual licensing**: Core is always Apache 2.0; commercial add-ons by ecosystem companies use their own licenses

We believe that **commercial adoption is essential** for sustainability. Companies building on Oshi create jobs, provide support, and contribute back improvements.

## Get Involved

- **Developers**: See [CONTRIBUTING.md](CONTRIBUTING.md) for setup and guidelines
- **Healthcare Professionals**: Review clinical workflows in `docs/guides/clinical/`
- **Device Engineers**: Contribute to open device designs in `devices/`
- **Architects & Designers**: Improve facility blueprints in `facilities/`
- **Policy & Standards**: Help shape FHIR profiles and compliance in `standards/`

## Status

This project is in the **Foundation Phase** — establishing architecture, standards, and governance. See the [Implementation Roadmap](docs/roadmap/ROADMAP.md) for the full plan.

---

*Oshi.network: Healthcare infrastructure should be a public good, not a profit center.*
