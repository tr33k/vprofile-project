# SonarQube

## Role in this deployment

SonarQube performed static/code-quality analysis on the codebase as part of
the pipeline, and the pipeline waited on the resulting quality gate before
allowing the build to proceed to artifact publishing.

## Configuration (from the Jenkinsfile)

The `CODE ANALYSIS with SONARQUBE` stage in the
[`Jenkinsfile`](../../Jenkinsfile):

```groovy
environment {
    scannerHome = tool 'sonarscanner4'
}

steps {
    withSonarQubeEnv('sonar-pro') {
        sh '''${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=vprofile \
            -Dsonar.projectName=vprofile-repo \
            -Dsonar.projectVersion=1.0 \
            -Dsonar.sources=src/ \
            -Dsonar.java.binaries=target/test-classes/com/visualpathit/account/controllerTest/ \
            -Dsonar.junit.reportsPath=target/surefire-reports/ \
            -Dsonar.jacoco.reportsPath=target/jacoco.exec \
            -Dsonar.java.checkstyle.reportPaths=target/checkstyle-result.xml'''
    }

    timeout(time: 10, unit: 'MINUTES') {
        waitForQualityGate abortPipeline: true
    }
}
```

This shows:

- A Jenkins-configured SonarQube scanner tool named `sonarscanner4`, and a
  SonarQube server connection named `sonar-pro` (both configured in Jenkins'
  global tool/system configuration, not visible from this repository)
- The project is analyzed under Sonar project key `vprofile`
  (`sonar.projectKey=vprofile`, `sonar.projectName=vprofile-repo`)
- Analysis combines JUnit test results, JaCoCo coverage, and the Checkstyle
  report generated in the Maven stage (see [maven.md](maven.md)) — i.e.
  Checkstyle findings feed into the SonarQube analysis rather than being a
  separate reporting path
- The pipeline explicitly waits up to 10 minutes for the quality gate result
  and aborts the build if the gate fails (`abortPipeline: true`)

No SonarQube server URL, token, or credential is present in the
`Jenkinsfile` — authentication is handled via the `withSonarQubeEnv('sonar-pro')`
wrapper, which resolves to a server connection configured in Jenkins itself.

## Notes

Exact SonarQube server details (URL, version, quality gate rule thresholds)
were not retained.
