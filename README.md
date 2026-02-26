# ddev-typo3-db-pull

A DDEV add-on that pulls a production TYPO3 database into your local DDEV environment with a single command.

## Quick Start

```bash
ddev add-on get eibiflo/ddev-typo3-db-pull
ddev update-db-setup
ddev update-db
```

## Prerequisites

Before using this add-on, make sure you have:

1. **DDEV >= v1.23.5** installed locally
2. **SSH key-based authentication** to the remote server (password authentication is not supported - the commands use SSH non-interactively)
3. **PHP CLI** installed on the remote server
4. **mysqldump** installed on the remote server
5. A **TYPO3 v12+** project using the Composer-based directory structure (`config/system/settings.php`)

## Setup

After installation, configure the remote server connection:

```bash
ddev update-db-setup
```

You will be prompted for:

| Setting | Example | Required |
|---|---|---|
| SSH user | `deployer` | yes |
| Server IP / hostname | `your.server.com` | yes |
| SSH port | `22` | no (default: 22) |
| Remote TYPO3 project path | `~/www.example.com/current` | yes |

The **remote path** must point to the TYPO3 project root where `config/system/settings.php` exists. For Deployer-based setups, this is typically the `current` symlink.

After saving, the SSH connection is automatically tested to verify your setup. The configuration is stored in `.ddev/.env.typo3-db-pull`.

## Usage

```bash
# Pull and import the production database
ddev update-db

# Only download the dump without importing
ddev update-db --skip-import
```

> **Note:** `ddev update-db` **replaces your local database** with the production dump. Make sure you don't have local-only data you need to keep.

With `--skip-import`, the dump file is saved to `.ddev/.downloads/db.sql.gz` and can be imported manually later:

```bash
ddev import-db --file=.ddev/.downloads/db.sql.gz
```

## How It Works

1. SSHs into the remote server and reads DB credentials directly from the TYPO3 PHP configuration (`settings.php` / `additional.php`)
2. Runs a two-pass `mysqldump` via SSH (table structures first, then data) - no files are written on the production server
3. Imports the gzipped dump into the local DDEV database

The dump uses `--single-transaction --skip-lock-tables` so production traffic is not affected. The DB password is handled entirely within PHP on the remote server and never passed as a shell argument.

## Skipped Tables

The following tables have their data excluded from the dump (table structures are always kept):

- `sys_log`
- `sys_history`
- `be_sessions`
- `fe_sessions`
- `sys_refindex`
- `cache_treelist`

## Reconfigure

Run `ddev update-db-setup` again, or update individual values directly:

```bash
ddev dotenv set .ddev/.env.typo3-db-pull --ssh-port=2222
```

## Uninstall

```bash
ddev add-on remove typo3-db-pull
```
