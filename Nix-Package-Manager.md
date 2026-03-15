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

## Telegram Command

```
/nix search python3          # Search for packages
/nix add python3             # Install a package
/nix list                    # List installed packages
/nix remove python3          # Remove a package
/nix upgrade                 # Upgrade all packages
/nix list @coder             # Target a specific agent
```
