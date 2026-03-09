# Contributing to Oshi.network

Thank you for your interest in contributing to open source healthcare infrastructure. Every contribution — from fixing a typo to designing a medical device — helps make healthcare more accessible worldwide.

## How to Contribute

### 1. Find Your Area

| Your Background | Where to Contribute |
|---|---|
| Software developer | `platform/`, `apps/`, `standards/api-contracts/` |
| Frontend/UX developer | `apps/*/frontend/`, design system |
| DevOps/Infrastructure | `platform/infra/`, deployment configs |
| Clinical informaticist | `standards/fhir-profiles/`, `standards/openehr-archetypes/` |
| Physician/Nurse/Clinician | Clinical workflow review, `docs/guides/clinical/` |
| Biomedical engineer | `devices/`, hardware designs |
| Electrical/Firmware engineer | `devices/firmware/`, device designs |
| Architect/Civil engineer | `facilities/`, building designs |
| Security researcher | `standards/security-policies/`, security audits |
| Technical writer | `docs/`, README files, guides |
| Translator | i18n files across all apps |
| Regulatory specialist | `devices/certification-guides/`, compliance docs |
| Data scientist/ML engineer | `platform/ai-engine/` |

### 2. Set Up Your Development Environment

```bash
# Clone the repository
git clone https://github.com/oshi-network/oshi-network.git
cd oshi-network

# Start the development stack
cd platform/infra
docker compose -f docker-compose.dev.yml up

# Run tests
./scripts/test-all.sh
```

### 3. Development Workflow

1. **Fork** the repository
2. **Create a branch** from `main` for your feature or fix
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** following the coding standards below
4. **Write tests** for any new functionality
5. **Run the test suite** to ensure nothing is broken
6. **Commit** with a clear message following conventional commits
7. **Push** to your fork and **open a Pull Request**

### 4. Commit Message Format

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`

**Scopes:** `ehr`, `fhir-server`, `auth`, `telehealth`, `pharmacy`, `lab`, `imaging`, `devices`, `facilities`, `infra`, `standards`, `docs`

**Examples:**
```
feat(ehr): add allergy recording to patient chart
fix(fhir-server): correct search parameter for Observation.category
docs(devices): add assembly instructions for vital signs monitor
test(auth): add integration tests for SMART on FHIR launch
```

## Coding Standards

### General
- Write clear, self-documenting code
- Follow the existing code style in each module
- Keep functions small and focused
- Write meaningful variable and function names

### Language-Specific

**TypeScript/JavaScript (Frontend, BFF)**
- ESLint + Prettier configuration provided
- Strict TypeScript mode
- React functional components with hooks
- Accessibility (WCAG 2.1 AA) required for all UI

**Python (AI Engine, Data Pipeline)**
- Black + isort + ruff for formatting/linting
- Type hints required
- pytest for testing
- Docstrings for public APIs

**Java (FHIR Server)**
- Google Java Style Guide
- JUnit 5 for testing
- Checkstyle enforced

**Rust (Platform Services, Firmware)**
- `cargo fmt` + `cargo clippy`
- Unit tests in same file, integration tests in `tests/`
- `unsafe` blocks require safety comments

**C (Firmware)**
- MISRA-C compliance for safety-critical code
- Clang-format configuration provided
- Unity test framework

### Healthcare-Specific Standards
- All clinical data models must reference FHIR resources
- Drug-related features must include safety checks
- Patient-facing content must be reviewed by a clinician
- Any AI/ML outputs must be clearly labeled as advisory

## Review Process

1. **Automated checks**: CI runs linting, tests, and FHIR validation
2. **Peer review**: At least one maintainer review required
3. **Clinical review**: Changes affecting clinical workflows require clinical reviewer sign-off
4. **Security review**: Changes to auth, encryption, or data access require security review
5. **Device review**: Hardware design changes require biomedical engineering review

## Reporting Issues

- **Bugs**: Use the bug report template in GitHub Issues
- **Features**: Use the feature request template
- **Security vulnerabilities**: See [SECURITY.md](SECURITY.md) — do NOT open public issues for security bugs
- **Clinical safety**: Label with `clinical-safety` for prioritized review

## Community

- **Discussions**: GitHub Discussions for questions and ideas
- **Chat**: Community chat (link TBD)
- **Meetings**: Monthly community calls (schedule TBD)
- **Working groups**: See [governance/WORKING_GROUPS.md](governance/WORKING_GROUPS.md)

## Contributor License Agreement

By contributing to Oshi.network, you agree that your contributions are licensed under the Apache License 2.0. You confirm that you have the right to submit the contribution and that it does not infringe on any third-party rights.
