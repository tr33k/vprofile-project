# Docker Compose Orchestration

## Role

[`docker-compose.yml`](../../docker-compose.yml) (repository root) defines
and wires together all five containers as a single multi-container
application: build instructions for the three custom images, the two stock
images, port mappings, named volumes, and (implicitly) the service-name
networking every service relies on to reach the others.

## Services

| Service | Image source | Container name | Host → container port | Volume |
|---|---|---|---|---|
| `vprodb` | built from `./Docker-files/db` | `vprocontainers` | `3306` → `3306` | `vprodbdata` → `/var/lib/mysql` |
| `vprocache01` | `memcached` (stock) | `vprocache01` | `11211` → `11211` | — |
| `vpromq01` | `rabbitmq` (stock) | `vpromq01` | `5672` → `5672` | — |
| `vproapp` | built from `./Docker-files/app` | `vproapp` | `8080` → `8080` | `vproappdata` → `/usr/local/tomcat/webapps` |
| `vproweb` | built from `./Docker-files/web` | `vproweb` | `80` → `80` | — |

See [app.md](app.md), [db.md](db.md), and [web.md](web.md) for the
Dockerfiles behind the three custom images.

## Networking

No custom `networks:` block is defined, so all five services join Compose's
default project network and can reach each other by **service name** —
this is exactly what the application and nginx config rely on:

- `application.properties` connects to `vprodb`, `vprocache01`, and `vpromq01`
  by service name (see below)
- the nginx config in [web.md](web.md) proxies to `vproapp:8080` by service name

## Volumes

Two named volumes persist data across container restarts:

- `vprodbdata` — MySQL data directory (`/var/lib/mysql`) for `vprodb`
- `vproappdata` — Tomcat webapps directory (`/usr/local/tomcat/webapps`) for `vproapp`

## `application.properties` integration

To connect to the containerized services instead of the Vagrant VM
hostnames used elsewhere in this repository,
[`src/main/resources/application.properties`](../../src/main/resources/application.properties)
was updated on this branch:

| Setting | Vagrant value (other branches) | Docker Compose value (this branch) |
|---|---|---|
| `jdbc.url` host | `db01` | `vprodb` |
| `jdbc.username` / `jdbc.password` | `admin` / `admin123` | `root` / `vprodbpass` |
| `memcached.active.host` | `mc01` | `vprocache01` |
| `rabbitmq.address` | `rmq01` | `vpromq01` |
| `rabbitmq.username` / `rabbitmq.password` | `test` / `test` | `guest` / `guest` |

These values match what's set in `docker-compose.yml` and the `vprodb`
Dockerfile above — they are not invented, they're read directly from those
files.

## Notes / observations

- The `vprodb` service's `container_name` (`vprocontainers`) differs from
  its service name (`vprodb`). Since Compose's internal DNS resolves the
  **service name**, not the `container_name` override, this doesn't affect
  connectivity between containers — it just means `docker ps` shows a
  different name than the service name used elsewhere in this file and in
  `application.properties`.
- The `vpromq01` service's `environment` block originally used
  `KEY=value` lines without colons, which doesn't match either of Compose's
  valid `environment:` syntaxes (YAML mapping `KEY: value`, or list
  `- KEY=value`). It has since been corrected to the mapping form
  (`RABBITMQ_DEFAULT_USER: guest`, `RABBITMQ_DEFAULT_PASS: guest`), matching
  the style already used by the `vprodb` service's `environment:` block.
- Whether this stack was run locally, on a specific host OS, or has since
  been torn down was not provided and is not documented here.
