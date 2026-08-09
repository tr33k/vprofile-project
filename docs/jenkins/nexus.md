# Nexus Repository Manager

## Role in this deployment

Nexus Repository Manager stored the build artifacts produced by the pipeline.
Publishing to an artifact repository (rather than only archiving in Jenkins)
gives built WARs and their `pom.xml` a versioned, addressable location that
downstream deployment steps can pull from, independent of Jenkins build
retention.

## Configuration (from the Jenkinsfile)

Environment block in the [`Jenkinsfile`](../../Jenkinsfile):

```groovy
environment {
    NEXUS_VERSION = "nexus3"
    NEXUS_PROTOCOL = "http"
    NEXUS_URL = "<the configured Nexus Repository Manager endpoint>"
    NEXUS_REPOSITORY = "vprofile-release"
    NEXUS_REPO_ID    = "vprofile-release"
    NEXUS_CREDENTIAL_ID = "nexuslogin"
    ARTVERSION = "${env.BUILD_ID}"
}
```

`NEXUS_URL` pointed at the Nexus Repository Manager instance used during this
hands-on project — it is not necessarily reachable now, and its specific
address is omitted here. `NEXUS_CREDENTIAL_ID` is a reference to a Jenkins
credentials binding (`nexuslogin`), not a credential value itself; the actual
username/password behind it is not present in this repository and is not
included in this documentation.

## Publish stage

The `Publish to Nexus Repository Manager` stage reads the built artifact
(`target/*.war`, based on the packaging type from `pom.xml`), and uses the
`nexusArtifactUploader` pipeline step to upload both the WAR and the
`pom.xml` to the `vprofile-release` repository on Nexus, versioned using the
Jenkins build ID (`ARTVERSION = "${env.BUILD_ID}"`).

## Notes

Exact Nexus server version, retention policy, and repository layout beyond
what's shown above were not retained.
