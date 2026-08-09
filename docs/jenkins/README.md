# Jenkins CI/CD — Overview

This documents a personal hands-on Jenkins CI/CD implementation for the
VProfile application build pipeline.

## Attribution

The application source in this repository (Spring MVC / Spring Security /
Spring Data JPA codebase, Vagrant boxes, Ansible playbooks) is the original
[vprofile-project](https://github.com/hkhcoder/vprofile-project) by
**hkhcoder**. The [`Jenkinsfile`](../../Jenkinsfile) itself is part of the
original repository's tooling, but the CI/CD implementation documented here —
configuring Jenkins, wiring it to GitHub, SonarQube, Nexus, and Slack, and
running/testing this pipeline end to end — is my own hands-on project work,
not a claim of authorship over the original application or pipeline script.

## Confirmed components

The following were configured and used as part of this hands-on CI/CD project:

- **Jenkins** — pipeline execution (Pipeline-as-Code via the repository's [`Jenkinsfile`](../../Jenkinsfile))
- **GitHub** — source repository, checkout, and webhook-triggered builds
- **Maven** — build and test execution
- **SonarQube** — static/code-quality analysis and quality gate
- **Nexus Repository Manager** — artifact publishing
- **GitHub Webhooks** — triggering Jenkins builds on repository changes
- **Slack** — build/pipeline notifications

## Architecture

```mermaid
flowchart LR
    GH[GitHub<br/>repository] -->|webhook-triggered build| JK[Jenkins<br/>Pipeline]
    JK --> MVN[Maven<br/>build]
    MVN --> TEST[Maven<br/>unit + integration tests]
    TEST --> SQ[SonarQube<br/>code analysis]
    SQ --> QG{Quality Gate}
    QG -->|pass| NX[Nexus<br/>artifact publish]
    QG -->|fail| ABORT[Pipeline aborted]
    NX --> SLACK[Slack<br/>notification]
```

This matches the stage order in the actual [`Jenkinsfile`](../../Jenkinsfile):
`BUILD` → `UNIT TEST` → `INTEGRATION TEST` → `CODE ANALYSIS WITH CHECKSTYLE` →
`CODE ANALYSIS with SONARQUBE` (includes the quality gate wait) → `Publish to
Nexus Repository Manager`. Checkstyle also runs as part of the pipeline and
feeds its report into the SonarQube analysis step — see
[maven.md](maven.md) and [sonarqube.md](sonarqube.md).

Slack notifications are not present as a step in the current `Jenkinsfile` in
this repository — see [slack.md](slack.md) for details on how that's
documented here.

## My hands-on work

I configured and tested this CI/CD pipeline as part of my own hands-on
project work: setting up the Jenkins server/tooling, connecting it to this
GitHub repository via webhook, running the Maven build/test stages, wiring in
SonarQube analysis with a quality gate, publishing build artifacts to Nexus,
and setting up Slack notifications for the pipeline. Exact server-level
configuration (URLs, credentials, job names, webhook secrets) is not included
in this documentation — see each page for what is and isn't verifiable from
the repository.

## Contents

- [Pipeline-as-Code](pipeline.md) — how the Jenkinsfile automates the workflow, end-to-end flow
- [GitHub Integration](github.md) — repository checkout
- [GitHub Webhooks](webhooks.md) — webhook-triggered builds
- [Maven](maven.md) — build and test stages
- [SonarQube](sonarqube.md) — code analysis and quality gate
- [Nexus](nexus.md) — artifact publishing
- [Slack](slack.md) — pipeline notifications
