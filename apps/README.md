# Layer 3: Clinical Applications

User-facing healthcare applications built on the Oshi platform services. Each application is independently deployable and follows a consistent architecture pattern.

## Application Architecture Pattern

```
┌────────────────────────────────────────┐
│           Frontend (React/Flutter)      │
│  ┌──────────────────────────────────┐  │
│  │  UI Components (Design System)   │  │
│  │  State Management (Zustand)      │  │
│  │  SMART on FHIR Client           │  │
│  └──────────────────────────────────┘  │
├────────────────────────────────────────┤
│        Backend-for-Frontend (BFF)       │
│  ┌──────────────────────────────────┐  │
│  │  API aggregation & shaping       │  │
│  │  Session management              │  │
│  │  Caching layer                   │  │
│  └──────────────────────────────────┘  │
├────────────────────────────────────────┤
│         Platform Services (FHIR)        │
│  ┌──────────────────────────────────┐  │
│  │  Auth service (identity)         │  │
│  │  FHIR server (data)             │  │
│  │  Event bus (notifications)       │  │
│  └──────────────────────────────────┘  │
└────────────────────────────────────────┘
```

## Applications

### `ehr/` — Electronic Health Records
The core clinical application. Patient chart, encounter management, clinical documentation, orders, and results review.

**Key features:**
- Patient demographics and registration
- Encounter management (ambulatory, inpatient, emergency)
- Clinical notes (structured and free-text with NLP assist)
- Problem list, medication list, allergy list
- Order entry (lab, imaging, medications, referrals)
- Results review with trending
- Care plans and clinical pathways
- Growth charts, immunization tracking
- Printable summaries and referral letters

### `telehealth/` — Telemedicine Platform
Video consultations, asynchronous messaging, and remote patient monitoring.

**Key features:**
- WebRTC-based video consultations
- Asynchronous secure messaging (store-and-forward)
- Remote patient monitoring integration (vitals from devices)
- Virtual waiting room
- Screen sharing for education
- Low-bandwidth mode (audio-only, compressed video)
- Recording with consent management

### `pharmacy/` — Pharmacy Management
Medication dispensing, inventory management, and drug safety.

**Key features:**
- Prescription management and e-prescribing
- Drug interaction and allergy checking
- Formulary management
- Inventory tracking and reorder alerts
- Controlled substance tracking
- Medication administration records (MAR)
- Patient medication education

### `lab/` — Laboratory Information System
Lab order management, result entry, and quality control.

**Key features:**
- Test catalog management
- Order receipt and accessioning
- Result entry (manual and instrument interface)
- Quality control (Westgard rules, Levey-Jennings)
- Reference range management
- Critical value alerting
- Specimen tracking
- External lab integration

### `imaging/` — Radiology & Imaging
PACS viewer, radiology worklist, and structured reporting.

**Key features:**
- DICOM image viewer (based on OHIF/Cornerstone.js)
- Radiology worklist (DICOM MWL)
- Structured reporting (FHIR DiagnosticReport)
- Image annotation and measurement
- Prior study comparison
- AI-assisted detection overlay
- Teleradiology support

### `scheduling/` — Appointment & Resource Scheduling
Multi-provider, multi-location scheduling with self-service booking.

**Key features:**
- Provider schedule templates
- Appointment booking (staff and patient self-service)
- Resource scheduling (rooms, equipment)
- Waitlist management
- Automated reminders (SMS, email, WhatsApp)
- Overbooking rules and conflict detection
- Multi-location support

### `billing/` — Revenue Cycle Management
Claims processing, coding, and financial management.

**Key features:**
- Charge capture from clinical workflows
- ICD-10 and CPT/HCPCS coding
- Claim generation and submission
- Insurance eligibility verification
- Payment posting and reconciliation
- Patient billing and statements
- Country-specific billing adapters (NHS, NHIF, etc.)

### `patient-portal/` — Patient-Facing Application
Self-service access for patients to manage their health.

**Key features:**
- View medical records (lab results, medications, immunizations)
- Appointment self-scheduling
- Secure messaging with care team
- Medication refill requests
- Health education content
- Care plan tracking
- Proxy access (parents for children, caregivers)
- Multi-language support

### `clinical-decision/` — Clinical Decision Support
Rule-based and AI-powered clinical alerts and guidance.

**Key features:**
- CDS Hooks integration (standard trigger points)
- Drug-drug interaction alerts
- Clinical guideline recommendations
- Risk score calculations (HEART, Wells, CURB-65, etc.)
- Preventive care reminders
- Clinical pathway navigation
- Evidence links and references
- Alert fatigue management (smart suppression)

## Shared Components

All apps share a common design system and component library:
- **oshi-ui**: React component library (accessible, i18n-ready)
- **oshi-fhir-client**: TypeScript FHIR client with SMART on FHIR
- **oshi-hooks**: Shared React hooks for auth, data fetching, offline state
