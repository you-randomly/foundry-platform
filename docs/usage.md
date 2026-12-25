# Foundry Platform Usage Guide

A [kro](https://kro.run/)-based platform for managing Foundry VTT instances with automated license compliance via Kubernetes Leases.

## Overview

This platform enforces Foundry VTT's licensing requirement that only one instance per license can be publicly accessible at a time. It provides:

- **License management** via `FoundryLicense` (creates a `coordination.k8s.io/v1` `Lease`)
- **Instance provisioning** via `FoundryInstance` (Deployment with monitor/proxy sidecar, Service, `HTTPRoute`, optional PVC and `DNSEndpoint`)
- **Password generation & rotation** via `FoundryPassword` (ESO `ExternalSecret` backed by `ClusterGenerator`)
- **Reactive routing** — when a `FoundryInstance` holds the license `Lease`, its `HTTPRoute` points to `foundry-<name>`; otherwise it points to `foundry-standby-page`
- **Safe switchovers** with player detection, active connection checks, and an interactive "Are you still there?" presence prompt
- **Discord bot integration** for status, create, update, password management, backup archives, and deletion

## Creating Resources

### 1. Create a `FoundryLicense`

```yaml
apiVersion: foundry.platform/v1alpha1
kind: FoundryLicense
metadata:
  name: my-license
  namespace: foundry-vtt
spec:
  licenseSecretRef:
    name: foundry-license
    key: license-key
  activeInstanceName: main-campaign
  switchMode: block  # "block" (default) or "force"
  leaseDurationSeconds: 60
  gateway:
    parentRef:
      name: cilium-gateway-external
      namespace: default
    dnsTarget: "203.0.113.10"
    publicIP: "203.0.113.10"   # Optional; creates DNSEndpoint when non-empty
    baseDomain: "foundry.example.com"
  owner: "gm@example.com"
```

### 2. Create a `FoundryPassword` (Optional)

If `adminPasswordSecretRef.name` is omitted on a `FoundryInstance`, it defaults to the secret `foundry-password-<instance-name>`.

```yaml
apiVersion: foundry.platform/v1alpha1
kind: FoundryPassword
metadata:
  name: foundry-password-main-campaign
  namespace: foundry-vtt
spec:
  type: instance  # "default" or "instance"
  instanceRef:
    name: main-campaign
```

To force regeneration, update `spec.rotateRequestedAt` to a new timestamp string (this sets the `force-sync` annotation on the managed `ExternalSecret`).

### 3. Create a `FoundryInstance`

```yaml
apiVersion: foundry.platform/v1alpha1
kind: FoundryInstance
metadata:
  name: main-campaign
  namespace: foundry-vtt
spec:
  licenseRef:
    name: my-license
  foundryVersion: "13.347.0"
  resources:
    cpu: "100m"
    memory: "256Mi"
  storageBackend: pvc  # "nfs" (default) or "pvc"
  pvcStorageSize: "10Gi"
  proxySSL: true
  proxyPort: 443
```

## Instance Configuration

### Activation & Switchover Modes

Instances are requested to become active via `FoundryLicense.spec.activeInstanceName`, not directly on the `FoundryInstance`. The `FoundryLicense` RGD writes two annotations onto its `Lease`:
- `foundry.platform/requested-instance`
- `foundry.platform/switch-mode` (`block` or `force`)

Behavior when a switch is requested:
- **`block` (default)**: The current holder only releases the Lease when safe to interrupt (no connected players/activity, or after an unacknowledged presence challenge expires).
- **`force`**: The current holder immediately releases the Lease so the requested instance can take over.

### Storage Backends

| Value | Description |
|-------|-------------|
| `nfs` | Mounts NFS server (`nfsServer`, default `192.168.200.184`) at `nfsBasePath` or `/volume1/foundry/instances/<name>` |
| `pvc` | Creates a `ReadWriteOnce` `PersistentVolumeClaim` named `foundry-<name>-data` sized to `pvcStorageSize` |

## Monitor Sidecar & Reverse Proxy

Each `FoundryInstance` runs a `monitor` sidecar container (`python3 -m foundry_lib.sidecar_monitor`) on port `8080` in front of Foundry VTT:

- **Health check**: `/__platform/healthz`
- **Lease coordination**: Acquires, renews, and releases the license `Lease` based on `foundry.platform/requested-instance` and `foundry.platform/switch-mode`
- **Presence prompt**: Injects a lightweight prompt into Foundry responses during contended switches so active users can acknowledge and snooze a handover
- **Backup streaming**: Serves signed backup downloads at `/__platform/backups/download` (routed directly to `foundry-<name>` even when the instance is on standby)

## Discord Bot Commands

See [discord-bot/SETUP.md](../discord-bot/SETUP.md) for setup details. Available commands:
- `/vtt-help` — Command help
- `/vtt-status` — View instance status, active/standby state, and Lease holder
- `/vtt-create` — Create a new `FoundryInstance`
- `/vtt-update` — Switch active instance or update configuration
- `/vtt-backup` — Request a backup archive sent via DM with signed download link
- `/vtt-password` — Show or rotate admin passwords
- `/vtt-delete` — Delete an instance you created

## Status Fields

- **`FoundryLicense.status`**: `activeInstance`, `requestedInstance`, `leaseDurationSeconds`, `blockedReason`
- **`FoundryInstance.status`**: `phase`, `isActive`, `leaseHolder`, `requestedHolder`
- **`FoundryPassword.status`**: `phase`, `ready`, `message`, `secretName`, `lastRefreshed`

## Directory Structure

```
foundry-platform/
├── kro/                 # kro ResourceGraphDefinitions & ClusterGenerator
├── deploy/
│   ├── kro/             # FluxCD deployment path (RGDs, standby page, Discord bot)
│   ├── flux/            # Reference FluxCD Kustomization & kro HelmRelease
│   └── examples/        # Example production FoundryLicense manifest
├── lib/foundry_lib/     # Shared sidecar library (activity, backup, presence, proxy, monitor)
├── sidecar/             # Sidecar monitor Dockerfile
├── standby-page/        # Standby landing page & API server
├── discord-bot/         # Standalone Discord bot
├── examples/            # Sample FoundryLicense & FoundryInstance manifests
├── docs/                # Platform documentation
└── tests/               # Unit tests
```
