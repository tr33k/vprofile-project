# Jenkins Pipeline-as-Code

## How the pipeline automates the workflow

The CI/CD workflow is defined as Pipeline-as-Code in the repository's
[`Jenkinsfile`](../../Jenkinsfile) — a declarative Jenkins pipeline checked
into source control alongside the application, rather than configured
click-by-click in the Jenkins UI. This means the build/test/analysis/publish
sequence is versioned, reviewable, and reproducible.

The pipeline declares:

```groovy
tools {
    jdk "JDK17"
    maven "MAVEN3.9"
}
```

so the Jenkins agent uses a specific JDK and Maven version (configured as
named tools in Jenkins), matching the project's Java 17 target
(`maven.compiler.source`/`target` in [`pom.xml`](../../pom.xml)).

## Stages

In order, as defined in the `Jenkinsfile`:

1. **BUILD** — `mvn clean install -DskipTests`, then archives the built WAR (`archiveArtifacts artifacts: '**/target/*.war'`)
2. **UNIT TEST** — `mvn test`
3. **INTEGRATION TEST** — `mvn verify -DskipUnitTests`
4. **CODE ANALYSIS WITH CHECKSTYLE** — `mvn checkstyle:checkstyle`
5. **CODE ANALYSIS with SONARQUBE** — runs `sonar-scanner` against the SonarQube server, then waits on the quality gate result (see [sonarqube.md](sonarqube.md))
6. **Publish to Nexus Repository Manager** — uploads the built WAR and `pom.xml` to Nexus using the `nexusArtifactUploader` step (see [nexus.md](nexus.md))

Each stage's steps and configuration are documented in more detail on the
per-tool pages linked from [README.md](README.md).

## End-to-end pipeline flow

1. A change is pushed to the GitHub repository.
2. A GitHub webhook triggers a Jenkins build (see [webhooks.md](webhooks.md)).
3. Jenkins checks out the source from GitHub (see [github.md](github.md)).
4. Maven builds the WAR and runs unit and integration tests (see [maven.md](maven.md)).
5. Checkstyle runs static analysis; SonarQube performs code-quality analysis using the Checkstyle, JUnit, and JaCoCo reports, and the pipeline waits for the SonarQube quality gate result (see [sonarqube.md](sonarqube.md)).
6. If the quality gate passes, the built artifact (and its `pom.xml`) is published to Nexus Repository Manager (see [nexus.md](nexus.md)). If the quality gate fails, the pipeline aborts (`abortPipeline: true` in the `Jenkinsfile`).
7. Slack receives a pipeline/build notification (see [slack.md](slack.md)).

This sequence is drawn directly from the stage order and step configuration
in the actual [`Jenkinsfile`](../../Jenkinsfile), not a generic tutorial
description.
