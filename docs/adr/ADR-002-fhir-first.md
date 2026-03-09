# ADR-002: FHIR as the Primary Data Standard

## Status
Accepted

## Context
Healthcare has many data standards (HL7v2, HL7v3, CDA, FHIR, OpenEHR, custom). We need to choose a primary standard for Oshi's internal data representation while supporting interoperability with others.

## Decision
**HL7 FHIR R4 (with R5 migration path)** is the primary data standard for all Oshi components.

## Rationale

1. **Industry momentum**: FHIR is mandated by US regulation (21st Century Cures Act), adopted by EU (EHDS), and growing globally
2. **RESTful and modern**: JSON/REST-native, unlike HL7v2 (pipe-delimited) or CDA (XML-heavy)
3. **Extensible**: Profiles and extensions allow customization without breaking the base
4. **Ecosystem**: Massive tooling ecosystem (HAPI, SMART on FHIR, CDS Hooks, Bulk Data)
5. **Developer friendly**: Lower barrier to entry than OpenEHR archetypes or HL7v3 RIM

## OpenEHR Role
OpenEHR is used **alongside** FHIR for complex clinical modeling where FHIR resources are insufficient (e.g., detailed nursing assessments, complex clinical pathways). OpenEHR archetypes serve as the clinical knowledge layer, with FHIR as the interoperability layer.

## Interoperability
- **HL7v2**: Supported via the Interoperability Bus (translation to/from FHIR)
- **CDA/CCDA**: Import/export supported for legacy system integration
- **DICOM**: Native support in imaging module with FHIR ImagingStudy references
- **Custom formats**: Adapter framework for country-specific requirements

## Consequences
- Must maintain FHIR conformance testing
- Some clinical concepts require custom profiles (additional maintenance)
- OpenEHR community may view this as insufficient clinical modeling
- HL7v2 legacy systems require translation layer (already planned)
