# Backup and updates

## Two kinds of backup

| | Database dump | Backup file of the app |
|---|---|---|
| How | scheduled task with `pg_dump` | **Administration › Backup** (superusers) |
| Content | database | database content **and** files (logos, documents) |
| Passwords | included | not included – users choose new ones after an import |
| Use for | daily, unattended backups | moving to another installation, a copy independent of PostgreSQL |

Recommended: the daily task from the [installation guide](https://github.com/BrainX9/priscoma/blob/main/docs/installation-synology.md#7-daily-backup), plus a copy of `backups` and `media` to an external target (e.g. Hyper Backup).

An import of a backup file **replaces everything** and signs all users out. Backups of older versions (0.1.0 and later) can be imported. [Details](https://github.com/BrainX9/priscoma/blob/main/docs/operations.md#backup-file-of-the-app-export-and-import)

## Updating

Superusers see **Update x.y.z** in the sidebar when a new version exists. Make a backup, then in the project folder:

```bash
cd /volume1/docker/priscoma && sudo docker compose pull
```

```bash
sudo docker compose up -d
```

Migrations run automatically. The Compose file itself rarely changes; the release notes say when it does. Pinning or going back to a version: [Operations › Update](https://github.com/BrainX9/priscoma/blob/main/docs/operations.md#update).

After an update, every user sees a short **What's new** window once. It can be read again under **What's new** in the user menu. Members of the group **Systemmail** also get it by email, and superusers in that group get an email when a new version is available ([System emails](Reminders-and-Email#system-emails)).

- [Moving to the new name (0.14.0)](https://github.com/BrainX9/priscoma/blob/main/docs/operations.md#moving-to-the-new-name-0140)
- [Releases and release notes](https://github.com/BrainX9/priscoma/releases)
