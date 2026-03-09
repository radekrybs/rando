# Layer 0: Standards & Specifications

This layer defines the shared contracts, data models, and policies that all other Oshi layers depend on. Nothing in Oshi should deviate from these specifications without an explicit ADR.

## Structure

### `fhir-profiles/`
Custom FHIR StructureDefinitions, ValueSets, CodeSystems, and CapabilityStatements.

- **Base profiles**: Oshi-specific constraints on core FHIR resources (Patient, Encounter, Observation, etc.)
- **Regional profiles**: Country/region-specific extensions (e.g., national ID systems, local coding systems)
- **Conformance**: CapabilityStatements declaring what each Oshi module supports
- **Testing**: FHIR validation test suites using the FHIR Validator

### `openehr-archetypes/`
OpenEHR archetypes and templates for complex clinical models.

- Used where FHIR resource granularity is insufficient
- Mapped to FHIR via defined transformation rules
- Examples: detailed nursing assessments, complex clinical pathways, structured clinical trials

### `api-contracts/`
OpenAPI 3.1 and AsyncAPI specifications for every Oshi service.

- Each service publishes its API contract here
- Contracts are versioned and backward-compatible
- AsyncAPI specs define event schemas for the message bus
- Used for code generation, documentation, and contract testing

### `security-policies/`
Security and compliance framework definitions.

- Authentication/authorization flows
- Encryption requirements (at rest, in transit, field-level)
- Audit logging requirements (IHE ATNA profile)
- Consent management policies
- Penetration testing guidelines
- Compliance mappings: HIPAA, GDPR, LGPD, POPIA, country-specific

### `data-models/`
Canonical data schemas shared across the stack.

- Relational schemas (PostgreSQL DDL) for each domain
- FHIR ↔ Relational mapping definitions
- Reference data (ICD-10, SNOMED CT subset, LOINC, RxNorm mappings)
- Data dictionary with clinical definitions

## Guiding Principles

1. **Standards over custom**: Always prefer an existing standard over inventing something new
2. **Profile don't fork**: Extend FHIR via profiles, never modify base resources
3. **Backward compatible**: New versions must not break existing consumers
4. **Testable**: Every specification must have associated conformance tests
5. **Documented**: Every field, code, and constraint must have clinical rationale
