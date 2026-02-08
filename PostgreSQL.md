## Overview

Self-Hosted SimpleLogin runs a Postgresql database.

**Warning**: previous versions of this repository ran version `12.1`.
You can safely update the version of the container to `12.22`.
However this version is no longer supported.

It is recommended to upgrade following instructions from this page.

### Database maintenance

- [Backup](./backup-database.md)
- [Restore](./restore-database.md)

### How to upgrade

#### Minor version

Upgrading to a minor version is always safe.

- Stop the stack `./down.sh`
- Update the `postgres` container version.

```patch
  services:
    ## SIMPLE LOGIN
    ## ============

    postgres:
-     image: postgres:12.1
+     image: postgres:12.22
      container_name: sl-db
      env_file: .env
```

- Start the stack `./up.sh`
- Cleanup unused docker images.

### Major version (up to 17.7)

It is easier to restore a backup to a database running an updated
major version. Follow the steps outlined here to upgrade:

**Note**: those steps assume you are running version `12.1` by default
as initially documented.

- Stop Self-Hosted SimpleLogin (`docker compose down`)
- Run only the `postgres` container `sl-db` (no `sl-app`, `sl-email` or `sl-job-runner`) with version `12.22`. (`docker compose up -d postgres`)
- Backup the database
- Stop `sl-db` (`docker compose down`)
- Move the `./db/` folder for safety (`mv ./db/ ./db_pre_update/`)
- Update `simplelogin-compose.yaml` file to change `postgres` version

```patch
    postgres:
-     image: postgres:12.22
+     image: postgres:17.7
      container_name: sl-db
      env_file: .env
```

- Start `sl-db` with version `17.7`: this will create an empty database. (`docker compose up -d postgres`)
- Move the backup file to the new database folder. (`cp ./db_pre_update/simplelogin.backup ./db/`)
- Restore the database.
- Stop `postgres` (`docker compose down`)
- Start all containers (`docker compose up -d`)
- Cleanup unused docker images.
