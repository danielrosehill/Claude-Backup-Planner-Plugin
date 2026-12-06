---
name: complementary-plugins
description: List and install plugins that complement backup-planner: batch-optical-archivist, cloud-storage-tools, snap-it. Use on "related plugins".
---

# Complementary plugins

Plugins that split a job with `backup-planner` or hand work to and from it.

| Plugin | Marketplace | What it adds | Repo |
|--------|-------------|--------------|------|
| `batch-optical-archivist` | `danielrosehill` | Plan and burn batch M-Disc / BD-R / DVD archives from a source directory on Ubuntu, with copy multipliers for offsite duplicates | https://github.com/danielrosehill/Claude-Batch-Optical-Archivist-Plugin |
| `cloud-storage-tools` | `danielrosehill` | Routine rclone admin: install/update, add/list/edit/delete remotes, add/list/edit/remove mounts as systemd user units, config backup (one-off or… | https://github.com/danielrosehill/Rclone-Manager |
| `snap-it` | `danielrosehill` | Manage BTRFS snapshots via snapper and btrfs from Claude Code — create, list, diff, rollback, and prune subvolume snapshots | https://github.com/danielrosehill/Claude-Snap-It-Plugin |

## Procedure

1. Show the table above. Mark any plugin already installed (`claude plugins list`).
2. For each one the user wants, install it:
   ```bash
   claude plugins marketplace add danielrosehill/Claude-Code-Plugins   # once per machine
   claude plugins install batch-optical-archivist@danielrosehill
   claude plugins install cloud-storage-tools@danielrosehill
   claude plugins install snap-it@danielrosehill
   ```
3. If the user's setup discovers skills on demand instead of installing plugins (a skills catalogue or
   gateway), say so and don't install: search the catalogue for the plugin name instead.

## How they fit

- backup-planner sets the strategy, cloud-storage-tools makes the cloud and offsite copies, batch-optical-archivist burns the cold M-Disc tier.
- snap-it takes local snapshots before risky changes, backup-planner covers off-machine protection.
