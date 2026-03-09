# ADR-003: Offline-First Architecture

## Status
Accepted

## Context
Oshi targets global deployment, including regions with:
- Intermittent or no internet connectivity
- Low bandwidth (2G/3G)
- Unreliable power (solar/generator dependent)
- High latency satellite connections

A cloud-only architecture excludes billions of potential users.

## Decision
All clinical applications must function **fully offline** with automatic synchronization when connectivity is available.

## Design

### Local Data Store
- Each deployment maintains a local PostgreSQL instance (or SQLite for single-user)
- Clinical data is written locally first, always
- Local FHIR server serves all API requests

### Sync Engine
- **CRDT-based** (Conflict-free Replicated Data Types) for automatic conflict resolution
- Delta sync to minimize bandwidth
- Priority queue: critical clinical data syncs first
- Configurable sync schedules (continuous, hourly, daily, manual)

### Conflict Resolution
```
Priority Order:
1. Patient safety data (allergies, medications) → Last-write-wins with full audit
2. Clinical observations → Merge with provenance tracking
3. Administrative data → Standard CRDT merge
4. Media/documents → Content-addressed, no conflict possible
```

### Network Modes
| Mode | Behavior |
|---|---|
| **Online** | Real-time sync, full feature set |
| **Degraded** | Async sync, reduced media, cached reference data |
| **Offline** | Full local operation, queue all changes for sync |
| **Mesh** | Peer-to-peer sync between local devices (no internet) |

## Consequences
- Increased complexity in data layer
- Must handle merge conflicts carefully for clinical safety
- Local storage requirements increase
- Testing matrix expands significantly
- Enables deployment in 95%+ of global healthcare settings
