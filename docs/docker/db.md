# Database Container (vprodb)

## Role

Provides the MySQL database used by the application, pre-seeded from a SQL
dump on first startup. This is the containerized equivalent of the `db01`
MySQL VM in the Vagrant/Ansible setup, and of the RDS instance documented
under [`docs/aws/`](../aws/README.md).

## Dockerfile ([`Docker-files/db/Dockerfile`](../../Docker-files/db/Dockerfile))

```dockerfile
FROM mysql:8.0.33
LABEL "Project"="vprofile-project"
LABEL "Author"="deva"

ENV MYSQL_ROOT_PASSWORD="vprodbpass"
ENV MYSQL_DATABASE="accounts"

ADD db_backup.sql /docker-entrypoint-initdb.d/db_backup.sql
```

Based on the official `mysql:8.0.33` image. `MYSQL_ROOT_PASSWORD` and
`MYSQL_DATABASE=accounts` are set as image environment variables, and
[`db_backup.sql`](../../Docker-files/db/db_backup.sql) is added to
`/docker-entrypoint-initdb.d/` — the official MySQL image automatically
executes `.sql` files placed there against `MYSQL_DATABASE` the first time
the container starts with an empty data directory.

`Docker-files/db/db_backup.sql` is a copy of the project's database seed
data used specifically for this image's build context; it serves the same
purpose as, but is not necessarily byte-identical to,
[`src/main/resources/db_backup.sql`](../../src/main/resources/db_backup.sql)
referenced in the project's main [README](../../README.md).

## Compose configuration

In [`docker-compose.yml`](../../docker-compose.yml), this image is built from
context `./Docker-files/db`, tagged `vprodb`, run as container
`vprocontainers` (note: the container name differs from the service name
`vprodb` — see [compose.md](compose.md) for why this doesn't affect
connectivity), with host port `3306` mapped to container port `3306`, a
named volume `vprodbdata` mounted at `/var/lib/mysql` for persistence, and
`MYSQL_ROOT_PASSWORD=vprodbpass` set again at the Compose level (matching the
value baked into the Dockerfile).
