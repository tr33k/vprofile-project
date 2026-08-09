# Application Container (vproapp)

## Role

Runs the built VProfile WAR on Tomcat. This is the containerized equivalent
of the `app01` Tomcat VM in the Vagrant/Ansible setup, and of the EC2
Auto Scaling instances documented under [`docs/aws/`](../aws/README.md) —
here run as a single Docker container instead.

## Dockerfile ([`Docker-files/app/Dockerfile`](../../Docker-files/app/Dockerfile))

```dockerfile
FROM maven:3.9.9-eclipse-temurin-21-jammy AS BUILD_IMAGE
RUN git clone https://github.com/hkhcoder/vprofile-project
RUN cd vprofile-project && git checkout containers && mvn clean install -DskipTests

FROM tomcat:10-jdk21
LABEL "Project"="vprofile-project"
LABEL "Author"="deva"
RUN rm -rf /usr/local/tomcat/webapps/*
COPY --from=BUILD_IMAGE /vprofile-project/target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
CMD ["catalina.sh", "run"]
```

This is a two-stage build:

1. **`BUILD_IMAGE`** — based on `maven:3.9.9-eclipse-temurin-21-jammy`,
   clones the `vprofile-project` repository from GitHub and checks out the
   `containers` branch, then runs `mvn clean install -DskipTests` to produce
   the WAR.
2. **Runtime stage** — based on `tomcat:10-jdk21`, clears Tomcat's default
   `webapps/`, and copies the WAR from the build stage in as `ROOT.war` so
   the application is served at the container's root path (`/`) instead of
   under a WAR-name subpath. Exposes port 8080 and runs Tomcat via
   `catalina.sh run`.

## Notes

The build stage clones the source **from GitHub** (`git clone` + `git
checkout containers`) rather than using this repository checkout as the
build context via `COPY`. This means `docker build` on this Dockerfile
fetches whatever is currently pushed to the `containers` branch on GitHub at
build time — local, uncommitted changes in this working tree are **not**
included in the resulting image unless the Dockerfile is changed to build
from the local context instead.

## Compose configuration

In [`docker-compose.yml`](../../docker-compose.yml), this image is built from
context `./Docker-files/app`, tagged `vproapp`, run as container `vproapp`,
with host port `8080` mapped to container port `8080`, and a named volume
`vproappdata` mounted at `/usr/local/tomcat/webapps` for persistence. See
[compose.md](compose.md) for the full picture.
