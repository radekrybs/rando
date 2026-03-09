# Quick Start Guide

## Prerequisites

- Docker and Docker Compose v2+
- 4GB RAM minimum (8GB recommended)
- 10GB free disk space

## Single Clinic Deployment

The fastest way to get Oshi running is the single-clinic Docker Compose deployment.

### 1. Clone and Configure

```bash
git clone https://github.com/oshi-network/oshi-network.git
cd oshi-network

# Copy the example environment file
cp platform/infra/.env.example platform/infra/.env

# Edit the configuration (change default passwords!)
nano platform/infra/.env
```

### 2. Start Services

```bash
cd platform/infra
docker compose -f docker-compose.clinic.yml up -d
```

This starts:
- **FHIR Server** on port 8080
- **Auth Service (Keycloak)** on port 8180
- **EHR Application** on port 3000
- **PostgreSQL** on port 5432 (internal)

### 3. Access the Applications

| Service | URL | Default Credentials |
|---|---|---|
| EHR | http://localhost:3000 | admin / changeme |
| FHIR Server | http://localhost:8080/fhir | (API, use auth token) |
| Keycloak Admin | http://localhost:8180/admin | admin / changeme |

### 4. First Steps

1. Log into Keycloak and change the admin password
2. Create user accounts for clinical staff
3. Log into the EHR and register your first patient
4. Configure your facility details in Administration

## Health Center Deployment

For a multi-module deployment with pharmacy, lab, and scheduling:

```bash
docker compose -f docker-compose.healthcenter.yml up -d
```

## Kubernetes Deployment

For production deployments on Kubernetes:

```bash
# Add the Oshi Helm repository
helm repo add oshi https://charts.oshi.network
helm repo update

# Install with default values
helm install oshi oshi/oshi-network -f values-clinic.yaml

# Or customize
helm install oshi oshi/oshi-network -f my-values.yaml
```

See `platform/infra/helm/` for example values files for each deployment profile.

## Offline Deployment

For sites without internet access:

1. Download the offline bundle from the releases page
2. Transfer to the target machine via USB
3. Run the offline installer:
   ```bash
   ./install-offline.sh
   ```

## Next Steps

- [Clinical Workflow Guide](../clinical/WORKFLOWS.md) — How to use the EHR
- [Administration Guide](./ADMINISTRATION.md) — System configuration and management
- [Integration Guide](./INTEGRATION.md) — Connecting to external systems
- [Backup & Recovery](./BACKUP.md) — Data protection procedures
