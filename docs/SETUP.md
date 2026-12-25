# Foundry Platform Setup Guide

This guide explains how to deploy **Foundry Platform** using [kro](https://kro.run/), FluxCD, Gateway API, and External Secrets Operator (ESO).

## Prerequisites

The following components should be installed in your Kubernetes cluster:

| Component | Purpose | Notes |
|-----------|---------|-------|
| [kro](https://kro.run/) | Reconciles `FoundryLicense`, `FoundryInstance`, and `FoundryPassword` RGDs | `0.9.x`, requires `CELOmitFunction: true` feature gate |
| [FluxCD](https://fluxcd.io/) | GitOps delivery of `deploy/kro` | Syncs RGDs, `ClusterGenerator`, standby page, and Discord bot |
| [Gateway API](https://gateway-api.sigs.k8s.io/) | `HTTPRoute` CRDs and a Gateway implementation (e.g. Cilium Gateway) | Handles active/standby routing |
| [External Secrets Operator](https://external-secrets.io/) | `ExternalSecret` and `ClusterGenerator` (`Password`) | Required for `FoundryPassword` and credential sync |

### Optional Components

| Component | Purpose |
|-----------|---------|
| [external-dns](https://github.com/kubernetes-sigs/external-dns) | Creates DNS records from `DNSEndpoint` resources when `gateway.publicIP` is set |
| NFS Server | Persistent storage backend when `storageBackend: nfs` (default) |

> **Note:** For clusters without NFS access, set `storageBackend: pvc` on each `FoundryInstance`.

## 1. Install kro via FluxCD

Apply the reference `HelmRepository` and `HelmRelease` (from `oci://registry.k8s.io/kro/charts`):

```bash
kubectl apply -f deploy/flux/kro-helmrelease.yaml
kubectl wait --for=condition=Ready helmrelease/kro -n kro-system --timeout=180s
```

The `CELOmitFunction: true` feature gate is required because the RGDs use CEL `omit()` expressions for conditional fields (such as switching between `nfs` and `pvc` volumes and optional annotations/labels).

## 2. Deploy Foundry Platform via FluxCD

Apply the reference `GitRepository` and `Kustomization` pointing at `./deploy/kro`:

```bash
kubectl apply -f deploy/flux/foundry-kustomization.yaml
```

This deploys:
- `kro/cluster-generator.yaml` — ESO `ClusterGenerator` (`foundry-password`)
- `kro/rgd-foundry-license.yaml` — `FoundryLicense` RGD
- `kro/rgd-foundry-password.yaml` — `FoundryPassword` RGD
- `kro/rgd-foundry-instance.yaml` — `FoundryInstance` RGD
- `deploy/kro/foundry-standby-page.yaml` — `foundry-standby-page` Deployment/Service, `foundry-controller` RBAC, and `ReferenceGrant`
- `deploy/kro/foundry-discord-bot.yaml` — `foundry-discord-bot` Deployment and RBAC in `foundry-bot`

## 3. Configure Required Secrets

### Foundry Credentials & License (`foundry-vtt` namespace)

Create these secrets directly or via ESO `ExternalSecret`:

```bash
# Shared Foundry login credentials
kubectl create secret generic foundry-credentials \
  -n foundry-vtt \
  --from-literal=username=admin \
  --from-literal=password=<password> \
  --from-literal=adminPassword=<admin-key>

# Foundry VTT license key
kubectl create secret generic foundry-license \
  -n foundry-vtt \
  --from-literal=license-key=<your-license-key>
```

### Discord Bot Secret (`foundry-bot` namespace)

Create `discord-bot-secrets` in `foundry-bot` (see the commented example at the bottom of `deploy/kro/foundry-discord-bot.yaml`):
- `DISCORD_BOT_TOKEN` (required)
- `DISCORD_GUILD_ID` (optional, for instant slash-command sync in a guild)

## 4. Create a License and Instance

Apply the sample resources (adjust gateway, domain, and storage settings for your cluster):

```bash
kubectl apply -f examples/foundry-license.yaml
kubectl apply -f examples/foundry-instance.yaml
```

See [examples/](../examples/) and [deploy/examples/foundry-license-example.yaml](../deploy/examples/foundry-license-example.yaml) for reference manifests.

## Verification

```bash
# Check kro RGDs are Active
kubectl get resourcegraphdefinitions

# Check FluxCD sync
kubectl get gitrepository foundry-platform -n flux-system
kubectl get kustomization foundry-platform -n flux-system

# Check licenses, leases, and instances
kubectl get foundrylicenses,leases,foundryinstances -n foundry-vtt

# Check routing and workloads
kubectl get httproutes -n foundry-vtt
kubectl get pods -n foundry-vtt
kubectl get pods -n foundry-bot
```

## Troubleshooting

### RGD not becoming Active
Check kro controller logs and verify the `CELOmitFunction` feature gate is enabled:
```bash
kubectl logs -n kro-system -l app.kubernetes.io/name=kro
```

### Instance not taking over the Lease
Inspect the Lease annotations and monitor sidecar logs:
```bash
kubectl get lease <license-name> -n foundry-vtt -o yaml
kubectl logs -n foundry-vtt deploy/foundry-<instance-name> -c monitor
```

### FluxCD not syncing
Check the Kustomization status:
```bash
kubectl get kustomization foundry-platform -n flux-system -o yaml
```
