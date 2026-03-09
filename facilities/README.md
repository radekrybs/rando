# Layer 5: Open Source Facility Designs

Architectural blueprints, infrastructure plans, and construction guides for healthcare facilities at every scale. Designed for global applicability with regional adaptation.

## Design Principles

1. **Climate responsive**: Designs account for tropical, arid, temperate, and cold climates
2. **Resource appropriate**: Materials and methods available in target regions
3. **Infection control**: Airflow, surfaces, and workflows designed for IPC
4. **Expandable**: Facilities can grow incrementally as demand increases
5. **Technology integrated**: IT infrastructure (networking, power, cooling) is designed in from day one
6. **Accessible**: Full disability access per WHO standards
7. **Sustainable**: Solar-ready, water-efficient, natural ventilation where possible

## Facility Types

### `clinic-small/` — Primary Care Clinic (Rural)
For communities of 1,000-10,000 people.

**Spaces:**
- 1-3 consultation rooms
- 1 procedure/treatment room
- Waiting area
- Pharmacy dispensing window
- Records/admin room
- Staff area
- Sanitation facilities

**Specs:**
- Floor area: 80-150 m²
- Staff: 1-5 healthcare workers
- Power: Solar + battery (off-grid capable)
- Water: Rainwater harvesting + well/municipal
- IT: Single server (Oshi Edge profile), WiFi
- Cost target: $15,000-40,000 USD (construction)

### `clinic-medium/` — Community Health Center
For communities of 10,000-50,000 people.

**Spaces:**
- 5-10 consultation rooms (GP, maternal, pediatric, dental)
- Minor procedure room
- Point-of-care laboratory
- Pharmacy with storage
- Observation area (4-8 beds)
- Maternal/delivery room
- Waiting areas (separated by flow)
- Administration offices
- Staff facilities

**Specs:**
- Floor area: 300-600 m²
- Staff: 10-30 healthcare workers
- Power: Grid + solar backup + generator
- IT: Oshi Health Center profile, structured cabling
- Cost target: $80,000-200,000 USD

### `hospital-district/` — District Hospital
For populations of 50,000-200,000 people.

**Departments:**
- Emergency department
- Outpatient clinics (multi-specialty)
- Inpatient wards (medical, surgical, pediatric, maternity)
- Operating theaters (2-4)
- Laboratory
- Radiology (X-ray, ultrasound)
- Pharmacy
- Blood bank / transfusion
- Kitchen, laundry, CSSD
- Administration, medical records
- Mortuary

**Specs:**
- Beds: 50-200
- Floor area: 3,000-8,000 m²
- Staff: 50-300
- Power: Grid + generator + solar
- IT: Full Oshi Hospital profile, server room, structured cabling
- Cost target: $1-5M USD

### `hospital-regional/` — Regional / Tertiary Hospital
For populations of 500,000+ people.

**Additional departments (beyond district):**
- Intensive care unit (ICU/HDU)
- Advanced operating theaters (6+)
- Advanced imaging (CT, MRI, interventional)
- Specialized clinics (oncology, cardiology, neurology, etc.)
- Teaching/training facilities
- Research laboratories
- Helipad
- Multi-story design

**Specs:**
- Beds: 200-1000+
- Staff: 300-2000+
- Full redundant infrastructure
- IT: Full Oshi Enterprise profile, data center

### `lab-diagnostic/` — Standalone Diagnostic Laboratory
Centralized laboratory serving multiple facilities.

**Sections:**
- Sample reception and processing
- Hematology
- Clinical chemistry
- Microbiology
- Serology/Immunology
- Histopathology
- Molecular biology (PCR)
- Blood bank

### `modular-building/` — Prefabricated / Container-Based
Rapidly deployable healthcare spaces built from shipping containers or prefab modules.

**Configurations:**
- Single container: Consultation room or pharmacy
- Double container: Small clinic
- Multi-container: Field hospital
- Prefab panel system: Custom sizes

**Advantages:**
- Deployable in days (not months)
- Transportable by truck
- Stackable and expandable
- Climate-controlled
- Pre-wired for IT and power

### `infrastructure-specs/` — Shared Infrastructure Standards
Technical specifications shared across all facility types.

- **Electrical**: Power distribution, UPS, solar systems, medical gas
- **Water/Plumbing**: Water treatment, medical gas piping, waste management
- **HVAC**: Climate control, operating theater ventilation, isolation rooms
- **IT**: Network architecture, server room design, WiFi coverage planning
- **Fire safety**: Detection, suppression, evacuation routes
- **Medical gas**: Oxygen, compressed air, vacuum, nitrous oxide piping

## File Formats

All designs are provided in open formats:
- **Architecture**: IFC (BIM), DWG/DXF, PDF
- **3D Models**: FreeCAD, Blender
- **Diagrams**: Draw.io, SVG
- **Bills of Materials**: CSV, ODS
- **Construction guides**: Markdown + PDF
