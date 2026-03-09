# Security Policy

## Reporting Vulnerabilities

**DO NOT open public GitHub issues for security vulnerabilities.**

Instead, please report security vulnerabilities via email to: **security@oshi.network**

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact assessment
- Suggested fix (if any)

We will acknowledge receipt within 48 hours and provide a detailed response within 7 days.

## Supported Versions

| Version | Supported |
|---|---|
| Latest release | Yes |
| Previous minor | Security fixes only |
| Older | No |

## Security Architecture

Oshi follows a defense-in-depth approach:

### Authentication & Authorization
- OAuth 2.0 / OpenID Connect for all user authentication
- SMART on FHIR for clinical application authorization
- Multi-factor authentication support
- Role-based and attribute-based access control

### Data Protection
- AES-256 encryption at rest for all clinical data
- TLS 1.3 for all data in transit
- Field-level encryption for sensitive fields (SSN, HIV status, mental health)
- Patient consent-based data access controls

### Network Security
- mTLS between all internal services
- Network segmentation via Kubernetes network policies
- API gateway with rate limiting and threat detection
- No direct database access from application layer

### Audit & Compliance
- Immutable audit log (IHE ATNA profile)
- All data access logged with user identity and purpose
- Automated compliance reporting (HIPAA, GDPR)
- Regular security scanning (SAST, DAST, dependency audit)

## Responsible Disclosure

We follow a 90-day responsible disclosure policy. After reporting, we will:
1. Confirm the vulnerability within 48 hours
2. Provide an estimated timeline for a fix within 7 days
3. Release a patch within 90 days (critical vulnerabilities prioritized)
4. Credit the reporter in the security advisory (if desired)

## Bug Bounty

We plan to establish a bug bounty program as the project matures. Details will be published here when available.
