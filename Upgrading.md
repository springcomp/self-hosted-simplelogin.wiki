## Overview

### Upgrading to another upstream version

Self-Hosted Simplelogin runs Simplelogin as a set of Docker containers.
When upstream version changes, you MAY want to upgrade.

Refer to the [reference documentation](./upgrade-sl) for more details.

### Upgrading to another version of PostgreSQL

Refer to the [PostgresSQL](./PostgreSQL.md) for upgrade instructions.

### Upgrading from a previous NGINX-based setup

Current versions of Self-Hosted Simplelogin rely on Traefik to serve
the application. Traefik also uses LetsEncrypt internally to issue
SSL certificates.

Previous versions of this project were using NGINX and acme.sh.
Refer to the [upgrade page](./upgrade-from-nginx) for detailed instructions.
