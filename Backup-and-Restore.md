# Backup & Restore

Back up all praktor state (SQLite, NATS, agent workspaces, home dirs, nix stores) into a single zstd-compressed tarball, and restore it later.

## Backup

```sh
praktor backup -f /path/to/backup.tar.zst
```

Creates a tarball of all `praktor-*` Docker volumes. Each volume becomes a top-level directory in the archive.

## Restore

```sh
praktor restore -f /path/to/backup.tar.zst              # Fails if volumes exist
praktor restore -f /path/to/backup.tar.zst -overwrite    # Overwrites existing volumes
```

Restores volumes from a backup archive. Without `-overwrite`, refuses to restore if any target volume already exists.

Both commands accept `-image <name>` to override the helper container image (default: `alpine:3`).

## Scheduled Backups

The included `docker-compose.override.yml-prod` configures hourly automated backups using [Ofelia](https://github.com/netresearch/ofelia), a Docker job scheduler. It runs `praktor backup` inside the container and writes to a `./dumps` bind mount. Adjust the schedule or add your own jobs via Ofelia labels.
