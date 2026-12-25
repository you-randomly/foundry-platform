# Planned Features

This document outlines future enhancements for Foundry Platform.

---

## Volume Management Modes

Enhanced volume handling for worlds and plugins with three modes:

| Mode | Description |
|------|-------------|
| **`copied`** | Clone an existing instance's data to a new volume/NFS directory |
| **`shared`** | Use a shared volume across instances (useful for shared plugin libraries or world templates) |
| **`new`** | Create a fresh volume/NFS directory (current default behavior) |

### State Transitions

Volume modes will support controlled state transitions:

```mermaid
stateDiagram-v2
    [*] --> new
    new --> copied: Clone to new instance
    new --> shared: Convert to shared
    copied --> new: Detach copy
    shared --> copied: Snapshot shared state
```

> [!NOTE]
> State transitions will be validated to prevent data loss (e.g., blocking `shared → new` if other instances depend on the volume).

---

## Foundry API Integration

### Player Session Monitoring (Implemented ✅)

- **Real-time monitor**: A sidecar container (`lib/foundry_lib/sidecar_monitor.py`) queries Foundry's `/api/status` endpoint and inspects active connections.
- **Lease coordination**: Uses player and activity state to decide when a license `Lease` can safely be released during a switchover.
- **Presence prompt**: Reverse proxy (`lib/foundry_lib/proxy.py`) displays an interactive "Are you still there?" prompt during contended switches.

---

## Status Page Enhancements

### Activation Request Button

- Standby page includes "Request Activation" button
- Creates a K8s resource or webhook to request instance activation
- Optional approval workflow (manual or automated based on policy)

---

## Discord Integration (Implemented ✅)

> [!TIP]
> Located in `discord-bot/` as a standalone Python package.

### Bot Commands

| Command | Description |
|---------|-------------|
| `/vtt-status [<instance>]` | Show instance status (active/standby, Lease holder, version) |
| `/vtt-create <name> [options]` | Create a new `FoundryInstance` |
| `/vtt-delete <name>` | Delete an instance you created |
| `/vtt-update <name> [subcommands]` | Update instance configuration or switch active instance |
| `/vtt-backup <instance>` | Request a backup archive sent via DM with signed download link |
| `/vtt-password` | Show or rotate admin passwords |

### Ownership & RBAC

- **License Ownership**: Discord users can own licenses
- **Instance Ownership**: Instances owned by users via labels/annotations
- **Discord RBAC**:
  - Grant others permission to use licenses
  - Allow others to activate/manage instances
  - Role-based access (e.g., "Foundry Admin" role)

### License Controls

Licenses can define optional controls over attached instances:

```yaml
apiVersion: foundry.platform/v1alpha1
kind: FoundryLicense
metadata:
  name: dungeons-guild
spec:
  activeInstanceName: campaign-alpha
  # --- New Optional Controls ---
  defaults:
    foundryVersion: "13.347.0"
    proxySSL: true
  restrictions:
    maxInstances: 3
    allowedVersions: ["13.x"]
  sharedNfsRoot: /volume1/foundry/shared/dungeons-guild
  baseDomain: dungeons.example.com  # instances inherit: <instance>.dungeons.example.com
  ownership:
    discordUserId: "123456789"
    allowedActivators:
      - discordRoleId: "987654321"  # "Game Masters" role
```

---

## Foundry Version Selection

Allow users to specify their desired Foundry VTT version:

```yaml
apiVersion: foundry.platform/v1alpha1
kind: FoundryInstance
metadata:
  name: my-campaign
spec:
  foundryVersion: "13.348.0"  # Explicit version
  # OR
  foundryVersion: "latest"    # Track latest stable
  # OR
  foundryVersion: "13.x"      # Track latest in major version
```

### Version Management Features

- Version validation against available releases
- Upgrade/downgrade path validation (prevent breaking changes)
- Optional auto-update policy per instance or license

---

## Implementation Priority

| Priority | Feature | Complexity |
|----------|---------|------------|
| 🟢 High | Foundry version selection | Low |
| 🟢 High | Volume modes (basic) | Medium |
| ✅ Done | Player session monitoring & Lease coordination | Medium |
| 🟡 Medium | Status page activation button | Low |
| ✅ Done | Discord bot (status, create, update, backup, password, delete) | Medium |
| 🔴 Low | Volume state transitions | High |
| 🔴 Low | Discord RBAC & ownership | High |
| 🔴 Low | License controls & inheritance | High |

---

## Technical Status

The platform runs on **kro ResourceGraphDefinitions** with a Python sidecar monitor/proxy and a standalone Discord bot.

| Feature | Status | Implementation |
|---------|--------|----------------|
| Volume state machine | Planned | Not yet implemented |
| Foundry API calls | Complete ✅ | `lib/foundry_lib/foundry_api.py` |
| Sidecar monitor, proxy, presence, backup | Complete ✅ | `lib/foundry_lib/` & `sidecar/Dockerfile` |
| Discord integration | Complete ✅ | Standalone Cog-based bot in `discord-bot/` |
| Unit testing | Active ✅ | `python3 -m unittest discover -s tests -v` |
