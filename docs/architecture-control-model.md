# License Lease & Reactive Routing Architecture

This document describes the control model for Foundry VTT license enforcement using **kro ResourceGraphDefinitions (RGDs)** and **Kubernetes Leases**.

## Overview

Only one `FoundryInstance` per `FoundryLicense` may serve public Foundry traffic at a time. Instead of a central pipeline generating manifests for all instances, ownership is coordinated via a `coordination.k8s.io/v1` `Lease` owned by `FoundryLicense`, and each `FoundryInstance` reacts to that `Lease` via kro `externalRef`s.

## Component Roles

### `FoundryLicense` (RGD)
- **Manages**: A Kubernetes `Lease` with the same name and namespace as the license.
- **Signals intent**: Writes `foundry.platform/requested-instance` and `foundry.platform/switch-mode` (`block` or `force`) onto the `Lease` annotations.
- **Surfaces status**: Exposes `activeInstance` (current `lease.spec.holderIdentity`), `requestedInstance`, `leaseDurationSeconds`, and `blockedReason`.

### `FoundryInstance` (RGD)
- **Reads**: Parent `FoundryLicense` and its `Lease` via kro `externalRef`.
- **Manages**: Optional `PersistentVolumeClaim` (`storageBackend: pvc`), RBAC (`ServiceAccount`, `Role`, `RoleBinding`), `Deployment` (Foundry VTT + `monitor` sidecar), `Service`, `HTTPRoute`, and optional `DNSEndpoint`.
- **Reactive routing**: The `HTTPRoute` default rule targets:
  - `foundry-<name>:80` when `licenseLease.spec.holderIdentity == schema.metadata.name`
  - `foundry-standby-page:80` otherwise
- **Backup route**: `/__platform/backups/download` always routes to `foundry-<name>:80` so signed backup downloads remain accessible even when the instance is on standby.

### Monitor Sidecar (`lib/foundry_lib/sidecar_monitor.py`)
- Runs inside every `FoundryInstance` Pod on port `8080`, reverse-proxying HTTP and WebSocket traffic to Foundry VTT (`30000`).
- Watches the `Lease` and coordinates safe acquire/renew/release transitions:
  - If requested and the `Lease` is empty or expired, acquires the `Lease`.
  - If currently holding the `Lease` and another instance is requested:
    - In `force` mode, releases immediately.
    - In `block` mode, evaluates connected players and recent activity; when users are connected or an active tab is open, runs an interactive presence challenge ("Are you still there?") through the proxy before releasing on unacknowledged timeout.
- Never steals a valid `Lease` held by another instance.

---

## State Machine: Instance Activation

```mermaid
stateDiagram-v2
    [*] --> Standby: Instance Created

    state "Instance Default HTTPRoute" as Route {
        Standby --> Active: Lease.spec.holderIdentity == Instance.Name
        Active --> Standby: Lease.spec.holderIdentity != Instance.Name
    }

    state Standby {
        direction ltr
        B1: Backend = foundry-standby-page
    }

    state Active {
        direction ltr
        B2: Backend = foundry-<name>
    }

    Route --> [*]: Instance Deleted
```

---

## Sequence Diagram: Switchover with Lease Coordination

```mermaid
sequenceDiagram
    actor User
    participant FL as FoundryLicense (RGD)
    participant Lease as K8s Lease
    participant SidecarA as Instance A Sidecar
    participant SidecarB as Instance B Sidecar
    participant KRO as kro Controller
    participant Route as HTTPRoutes

    User->>FL: Update spec.activeInstanceName to "instance-b"
    FL->>Lease: Update annotation requested-instance="instance-b"
    SidecarA->>Lease: Sees requested-instance != "instance-a"

    alt switchMode == "force" or safe to interrupt
        SidecarA->>Lease: Release holderIdentity
    else switchMode == "block" and active users present
        SidecarA->>SidecarA: Issue presence prompt / record blocked reason
        Note over SidecarA: Wait until users leave, release, or challenge expires
        SidecarA->>Lease: Release holderIdentity
    end

    SidecarB->>Lease: Acquire holderIdentity="instance-b"
    Lease-->>KRO: externalRef update triggers reconcile
    KRO->>Route: Update instance-a -> foundry-standby-page
    KRO->>Route: Update instance-b -> foundry-instance-b
```

---

## Password Management (`FoundryPassword` RGD)

- `FoundryPassword` creates an ESO `ExternalSecret` referencing the shared `ClusterGenerator` named `foundry-password` (`kro/cluster-generator.yaml`).
- Updating `spec.rotateRequestedAt` sets the `force-sync` annotation on the `ExternalSecret` to regenerate the secret (`adminPassword`).
- Instances default to secret `foundry-password-<instance-name>` unless `spec.adminPasswordSecretRef.name` is explicitly provided.
