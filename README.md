# Foundry Platform

A [kro](https://kro.run/) ResourceGraphDefinition (RGD) platform for deploying and managing Foundry VTT instances with Kubernetes Lease coordination, External Secrets Operator, Gateway API routing, and GitOps via FluxCD.

## Architecture

```
FoundryLicense (RGD)  ──► Lease (coordination.k8s.io/v1)
                              ▲
                              │ acquires / renews / releases
FoundryInstance (RGD) ──► Deployment (Foundry VTT + monitor sidecar/proxy)
  ├── reads FoundryLicense & Lease via externalRef
  ├── Service (ClusterIP -> sidecar port 8080)
  ├── HTTPRoute (routes to foundry-<name> when Lease holder matches, else foundry-standby-page)
  ├── DNSEndpoint (optional, when license.spec.gateway.publicIP is set)
  └── PersistentVolumeClaim (optional, when storageBackend is "pvc")

FoundryPassword (RGD) ──► ExternalSecret ──► ClusterGenerator (foundry-password)
```

Each `FoundryInstance` runs a Python monitor sidecar (`sidecar/`, powered by `lib/foundry_lib/`) that:
- Coordinates active license ownership using a Kubernetes `Lease` (with `block` and `force` switch modes)
- Reverse-proxies HTTP/WebSocket traffic to Foundry VTT with an interactive presence prompt ("Are you still there?") during contended switches
- Tracks connected players and active world activity
- Streams signed backup archives for Discord bot `/vtt-backup` requests

## Repository Layout

```
foundry-platform/
├── .github/workflows/
│   └── build-images.yaml        # Unit tests + GHCR builds (sidecar, standby-page, discord-bot)
├── kro/                         # kro ResourceGraphDefinitions & ESO ClusterGenerator
│   ├── kustomization.yaml
│   ├── cluster-generator.yaml
│   ├── rgd-foundry-license.yaml
│   ├── rgd-foundry-instance.yaml
│   └── rgd-foundry-password.yaml
├── deploy/
│   ├── kro/                     # Production FluxCD Kustomization path (RGDs + standby page + bot)
│   ├── flux/                    # Reference FluxCD GitRepository/Kustomization & kro HelmRelease
│   └── examples/                # Example production FoundryLicense manifest
├── lib/foundry_lib/             # Shared Python library for sidecar monitor, proxy, presence, backup
├── sidecar/Dockerfile           # Sidecar monitor container image
├── standby-page/                # Node.js standby landing page & API server
├── discord-bot/                 # Standalone Discord bot (cogs for status/create/update/password/backup/delete)
├── examples/                    # Sample FoundryLicense and FoundryInstance CRs
├── docs/                        # Setup, usage, architecture, and planned features
└── tests/                       # Python unit tests
```

## Quick Start (FluxCD + kro)

1. Install kro (with the `CELOmitFunction` feature gate enabled):
   ```bash
   kubectl apply -f deploy/flux/kro-helmrelease.yaml
   ```
2. Sync the platform manifests from `./deploy/kro`:
   ```bash
   kubectl apply -f deploy/flux/foundry-kustomization.yaml
   ```
3. Verify resources:
   ```bash
   kubectl get resourcegraphdefinitions
   kubectl get kustomization foundry-platform -n flux-system
   kubectl get pods -n foundry-vtt
   kubectl get pods -n foundry-bot
   ```

See [docs/SETUP.md](docs/SETUP.md) for full prerequisites and secret configuration, and [docs/usage.md](docs/usage.md) for managing licenses, instances, passwords, and backups.

## Container Images

GitHub Actions (`.github/workflows/build-images.yaml`) builds and publishes three images to GHCR:
- `ghcr.io/you-randomly/foundry-platform/sidecar`
- `ghcr.io/you-randomly/foundry-platform/standby-page`
- `ghcr.io/you-randomly/foundry-platform/discord-bot`

## Development & Testing

### Run Unit Tests

```bash
pip install --no-cache-dir aiohttp
python3 -m unittest discover -s tests -v
```

### Validate Kustomize Manifests

```bash
kubectl kustomize deploy/kro
```

### Local Image Builds

Build the sidecar image from the repository root (it copies `lib/foundry_lib`):

```bash
docker build -t foundry-platform-sidecar:dev -f sidecar/Dockerfile .
docker build -t foundry-platform-standby-page:dev -f standby-page/Dockerfile standby-page
docker build -t foundry-platform-discord-bot:dev -f discord-bot/Dockerfile discord-bot
```

### Discord Bot

The Discord bot lives in `discord-bot/` as a standalone Python package. See [discord-bot/SETUP.md](discord-bot/SETUP.md) for setup and commands.
