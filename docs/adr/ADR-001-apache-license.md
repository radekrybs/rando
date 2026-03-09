# ADR-001: Use Apache License 2.0

## Status
Accepted

## Context
Oshi.network needs a license that:
1. Allows free use by anyone (individuals, NGOs, governments)
2. Permits commercial use and proprietary derivatives
3. Provides patent protection
4. Is widely recognized and trusted by enterprises
5. Encourages contribution back without mandating it (unlike copyleft)

## Options Considered

| License | Commercial Use | Patent Grant | Copyleft | Enterprise Friendly |
|---|---|---|---|---|
| MIT | Yes | No | No | Yes |
| Apache 2.0 | Yes | Yes | No | Yes |
| GPL 3.0 | Yes (with conditions) | Yes | Strong | Limited |
| AGPL 3.0 | Yes (with conditions) | Yes | Strong (network) | No |
| LGPL 3.0 | Yes | Yes | Weak | Moderate |
| MPL 2.0 | Yes | Yes | File-level | Moderate |

## Decision
**Apache License 2.0** for all Oshi core components.

## Rationale

1. **Patent protection**: Unlike MIT, Apache 2.0 includes an explicit patent grant and patent retaliation clause. This is critical for healthcare technology where patent trolls are active.

2. **Commercial adoption**: Companies can build proprietary products on top of Oshi without being required to open-source their additions. This drives enterprise adoption, which in turn funds the ecosystem.

3. **Enterprise trust**: Apache 2.0 is pre-approved by most corporate legal departments. GPL variants often face automatic rejection.

4. **Contribution model**: While not requiring it, Apache 2.0's contributor license agreement model encourages clean IP tracking.

5. **Precedent**: Major healthcare open source projects (HAPI FHIR, OpenMRS core) use permissive licenses successfully.

## Consequences
- Companies may build proprietary forks without contributing back
- Mitigated by: strong community, fast-moving upstream, trademark protection
- Some purists may prefer copyleft; we accept this trade-off for adoption
