# Docker — Overview

This documents a personal hands-on Docker containerization of the VProfile
application: three custom Docker images (app, database, web/reverse-proxy)
orchestrated with Docker Compose.

## Attribution

The application source in this repository (Spring MVC / Spring Security /
Spring Data JPA codebase, Vagrant boxes, Ansible playbooks, Jenkinsfile) is
the original [vprofile-project](https://github.com/hkhcoder/vprofile-project)
by **hkhcoder**. None of that application code was authored by me.

Everything under [`docs/docker/`](README.md) — the [`Docker-files/`](../../Docker-files)
Dockerfiles, [`docker-compose.yml`](../../docker-compose.yml), and the
corresponding update to
[`application.properties`](../../src/main/resources/application.properties)
— is my own hands-on work: I wrote these files myself as a containerization
exercise on top of the original application.

## Confirmed components

- **`vproapp`** — custom image: multi-stage build producing a Tomcat + WAR image
- **`vprodb`** — custom image: MySQL, pre-seeded from a SQL dump
- **`vproweb`** — custom image: nginx reverse proxy in front of the app
- **`vprocache01`** — stock `memcached` image
- **`vpromq01`** — stock `rabbitmq` image
- **Docker Compose** — orchestrates all five containers, service-name
  networking, and two named volumes

## Architecture

```mermaid
flowchart LR
    Client([Client]) -->|":80"| vproweb[vproweb<br/>nginx reverse proxy]
    vproweb -->|"proxy_pass → vproapp:8080"| vproapp[vproapp<br/>Tomcat + WAR]
    vproapp --> vprodb[(vprodb<br/>MySQL)]
    vproapp --> vprocache01[vprocache01<br/>Memcached]
    vproapp --> vpromq01[vpromq01<br/>RabbitMQ]
```

All five services are defined in a single [`docker-compose.yml`](../../docker-compose.yml)
at the repository root and communicate over Compose's default network using
their service names (see [compose.md](compose.md)).

## Per-component documentation

- [Application container (vproapp)](app.md)
- [Database container (vprodb)](db.md)
- [Web / reverse-proxy container (vproweb)](web.md)
- [Docker Compose orchestration](compose.md)

## My hands-on work

I wrote the Dockerfiles for the app, db, and web images, wrote the
`docker-compose.yml` that wires all five containers together (including the
named volumes and port mappings), and updated the application's
`application.properties` so it connects to the containerized MySQL,
Memcached, and RabbitMQ services (`vprodb`, `vprocache01`, `vpromq01`)
instead of the Vagrant VM hostnames (`db01`, `mc01`, `rmq01`) used elsewhere
in this repository. That change only applies on this branch.
