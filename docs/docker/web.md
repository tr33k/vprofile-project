# Web / Reverse-Proxy Container (vproweb)

## Role

An nginx reverse proxy in front of the application container, so the app is
reachable on the standard HTTP port (80) instead of Tomcat's port 8080
directly. This is the containerized equivalent of the ALB documented under
[`docs/aws/`](../aws/README.md), though implemented here as a single nginx
container rather than a managed load balancer.

## Dockerfile ([`Docker-files/web/Dockerfile`](../../Docker-files/web/Dockerfile))

```dockerfile
FROM nginx
LABEL "Project"="vprofile-project"
LABEL "Author"="deva"

RUN rm -rf /etc/nginx/conf.d/default.conf
COPY nginvproapp.conf /etc/nginx/conf.d/vproapp.conf
```

Based on the stock `nginx` image. Removes nginx's default site config and
replaces it with a custom config.

## nginx config ([`Docker-files/web/nginvproapp.conf`](../../Docker-files/web/nginvproapp.conf))

```nginx
upstream vproapp {
 server vproapp:8080;
}
server {
  listen 80;
location / {
  proxy_pass http://vproapp;
}
}
```

Defines an `upstream` named `vproapp` pointing at `vproapp:8080` — resolved
via Docker Compose's built-in service-name DNS (see [compose.md](compose.md))
rather than a hardcoded IP — and proxies all requests on port 80 to that
upstream.

## Compose configuration

In [`docker-compose.yml`](../../docker-compose.yml), this image is built from
context `./Docker-files/web`, tagged `vproweb`, run as container `vproweb`,
with host port `80` mapped to container port `80`. It depends on the
`vproapp` service being reachable by its service name on the shared Compose
network.
