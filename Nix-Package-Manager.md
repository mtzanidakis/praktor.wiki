# Nix Package Manager

Agents with `nix_enabled: true` can install any package from [nixpkgs](https://search.nixos.org/packages) on demand — no custom Docker images needed.

When an agent needs a missing tool (e.g. Python, ffmpeg), it will automatically search and install it via nix MCP tools. Installed packages persist across sessions.

## MCP Tools

| Tool | Description |
|---|---|
| `nix_search` | Search nixpkgs for packages |
| `nix_add` | Install a package |
| `nix_list_installed` | List installed packages |
| `nix_remove` | Remove a package |
| `nix_upgrade` | Upgrade all packages |

## Automatic Upgrades & Garbage Collection

Praktor runs a background process that automatically maintains nix packages across all `nix_enabled` agents:

1. **Upgrade all packages** — runs `nix profile upgrade --all` on each agent
2. **Garbage collection** — runs `nix-collect-garbage -d` to remove unreachable store paths

This cycle runs **once per day** with staggered scheduling to avoid resource contention:

- A **global random delay of 0–24 hours** is applied at gateway startup, so different Praktor instances don't upgrade simultaneously.
- Agents are **staggered 10–15 minutes apart** within a single upgrade cycle.

No extra configuration is needed — any agent with `nix_enabled: true` participates automatically.

## Telegram Command

```
/nix search python3          # Search for packages
/nix add python3             # Install a package
/nix list                    # List installed packages
/nix remove python3          # Remove a package
/nix upgrade                 # Upgrade all packages
/nix list @coder             # Target a specific agent
```
