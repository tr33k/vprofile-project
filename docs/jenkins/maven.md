# Maven

## Role in this deployment

Maven builds the application and runs its test suites as part of the Jenkins
pipeline. The Jenkins job uses a named Maven tool (`MAVEN3.9`) and JDK tool
(`JDK17`), declared in the `tools` block of the
[`Jenkinsfile`](../../Jenkinsfile), matching the project's Java 17 target
(`maven.compiler.source`/`target` in [`pom.xml`](../../pom.xml)).

## Build and test stages

From the [`Jenkinsfile`](../../Jenkinsfile):

| Stage | Command | Purpose |
|---|---|---|
| `BUILD` | `mvn clean install -DskipTests` | Compiles and packages the WAR without running tests, then archives it (`archiveArtifacts artifacts: '**/target/*.war'`) |
| `UNIT TEST` | `mvn test` | Runs unit tests |
| `INTEGRATION TEST` | `mvn verify -DskipUnitTests` | Runs integration tests via the `verify` phase, skipping unit tests (already run) |
| `CODE ANALYSIS WITH CHECKSTYLE` | `mvn checkstyle:checkstyle` | Generates a Checkstyle report, later consumed by SonarQube (see [sonarqube.md](sonarqube.md)) |

## Supporting Maven configuration

[`pom.xml`](../../pom.xml) also configures the **JaCoCo** Maven plugin
(`jacoco-maven-plugin`, prepare-agent at `process-resources`, report at
`post-integration-test`), which produces the `target/jacoco.exec` coverage
data referenced by the SonarQube analysis step (`sonar.jacoco.reportsPath`).

## Notes

None beyond the above — this reflects the actual Maven stages and plugin
configuration present in the repository.
