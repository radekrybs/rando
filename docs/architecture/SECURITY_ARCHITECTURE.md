# Security Architecture

## Threat Model

Oshi handles the most sensitive data that exists — personal health information. The threat model accounts for:

1. **External attackers**: Nation-state actors, ransomware groups, hacktivists
2. **Insider threats**: Malicious or negligent authorized users
3. **Supply chain**: Compromised dependencies or build pipelines
4. **Physical**: Device theft, facility compromise
5. **Regulatory**: Non-compliance leading to legal liability

## Defense in Depth

```
┌─────────────────────────────────────────────────────┐
│                    PERIMETER                          │
│  WAF · DDoS protection · API gateway · Rate limiting │
├─────────────────────────────────────────────────────┤
│                    NETWORK                            │
│  mTLS · Network policies · Segmentation · VPN        │
├─────────────────────────────────────────────────────┤
│                    APPLICATION                        │
│  OWASP Top 10 · Input validation · CSP · CORS        │
├─────────────────────────────────────────────────────┤
│                    IDENTITY                           │
│  OAuth 2.0 · MFA · RBAC+ABAC · Session mgmt         │
├─────────────────────────────────────────────────────┤
│                    DATA                               │
│  AES-256 at rest · TLS 1.3 in transit · Field-level  │
│  encryption · Key management (HSM/Vault)             │
├─────────────────────────────────────────────────────┤
│                    AUDIT                              │
│  Immutable log · Access tracking · Anomaly detection  │
├─────────────────────────────────────────────────────┤
│                    CONSENT                            │
│  Patient consent engine · Purpose-based access        │
│  Break-the-glass with audit · Data minimization       │
└─────────────────────────────────────────────────────┘
```

## Authentication Architecture

### User Authentication Flow
```
User → Login Page → Keycloak (OAuth 2.0 / OIDC)
                          │
                          ├── Username/Password
                          ├── MFA (TOTP / WebAuthn / SMS)
                          └── External IdP (SAML, social)
                          │
                          ▼
                    Access Token (JWT)
                    + Refresh Token
                          │
                          ▼
                    SMART on FHIR Scopes
                    (patient/*.read, user/Observation.write, etc.)
```

### Service-to-Service Authentication
- mTLS certificates for all internal communication
- Short-lived service tokens for API calls
- Certificate rotation via cert-manager

## Authorization Model

### RBAC Roles (Healthcare-Specific)
| Role | Description | Typical Permissions |
|---|---|---|
| `physician` | Licensed medical doctor | Full clinical read/write for assigned patients |
| `nurse` | Registered nurse | Clinical read, limited write (vitals, notes, medications) |
| `pharmacist` | Licensed pharmacist | Medication read/write, dispensing |
| `lab_tech` | Laboratory technician | Lab orders and results |
| `radiologist` | Radiology specialist | Imaging read/write, reporting |
| `admin` | Administrative staff | Scheduling, billing, demographics (no clinical) |
| `patient` | Patient (portal access) | Own records only (read), messaging |
| `system_admin` | IT administrator | System configuration (no clinical data) |

### ABAC Attributes
- **Facility**: User can only access data from their facility (unless cross-facility role)
- **Department**: Further restricts to department-level data
- **Care relationship**: Physicians only see patients they have an active encounter with
- **Sensitivity**: HIV, mental health, substance abuse records require additional authorization
- **Purpose**: Access must have a declared purpose (treatment, payment, operations, research)

### Break-the-Glass
- Emergency override for access controls in life-threatening situations
- Requires documented reason
- Triggers immediate audit alert
- Reviewed by compliance officer within 24 hours

## Data Protection

### Encryption
| Layer | Method | Key Management |
|---|---|---|
| At rest (database) | AES-256-GCM | HashiCorp Vault or AWS KMS |
| At rest (files) | AES-256-GCM | Same key management |
| In transit | TLS 1.3 | cert-manager with Let's Encrypt or internal CA |
| Field-level | AES-256-GCM per field | Separate keys per sensitivity class |
| Backup | AES-256-GCM | Offline key escrow |

### Sensitive Field Classes
- **Class A (highest)**: HIV status, mental health, substance abuse, genetic data
- **Class B**: Diagnoses, medications, lab results
- **Class C**: Demographics, encounters, administrative data

### Data Minimization
- APIs return only fields the requester is authorized to see
- Audit logs record which fields were accessed
- Research exports use k-anonymity and differential privacy

## Audit Logging

### IHE ATNA (Audit Trail and Node Authentication)
Every data access generates an immutable audit event:

```json
{
  "eventType": "read",
  "timestamp": "2024-01-15T10:30:00Z",
  "user": { "id": "dr-smith", "role": "physician" },
  "patient": { "id": "patient-123" },
  "resource": "Observation/blood-pressure-456",
  "facility": "clinic-nairobi-01",
  "purpose": "treatment",
  "outcome": "success",
  "clientIP": "10.0.1.50",
  "userAgent": "Oshi-EHR/1.0"
}
```

### Audit Storage
- Write-once storage (append-only)
- Cryptographic chaining (tamper detection)
- Retained per regulatory requirements (minimum 7 years)
- Searchable for compliance investigations

## Compliance Mapping

| Requirement | HIPAA | GDPR | Implementation |
|---|---|---|---|
| Access controls | §164.312(a) | Art. 32 | RBAC + ABAC + consent |
| Encryption at rest | §164.312(a)(2)(iv) | Art. 32 | AES-256 via Vault |
| Encryption in transit | §164.312(e) | Art. 32 | TLS 1.3 |
| Audit logging | §164.312(b) | Art. 30 | IHE ATNA |
| Right to access | §164.524 | Art. 15 | Patient portal export |
| Right to delete | — | Art. 17 | Soft delete + anonymization |
| Breach notification | §164.408 | Art. 33 | Automated detection + workflow |
| Data minimization | §164.502(b) | Art. 5(1)(c) | Field-level access control |
| Consent | §164.508 | Art. 7 | Consent management engine |

## Supply Chain Security

- Dependency scanning (Dependabot, Snyk)
- SBOM generation for every release
- Signed container images (Cosign/Sigstore)
- Signed commits required for maintainers
- Reproducible builds where feasible
