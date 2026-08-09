# GitHub Integration

## Role in this deployment

GitHub hosted the source repository that Jenkins built from. This is the
repository you are reading right now — the [`Jenkinsfile`](../../Jenkinsfile)
that defines the pipeline lives in the repository root and is checked out by
Jenkins as part of running the job.

## Repository checkout

The [`Jenkinsfile`](../../Jenkinsfile) does not contain an explicit `checkout`
step — this is normal for a Jenkins Pipeline job configured to pull from
SCM (e.g. a "Pipeline script from SCM" job, or a multibranch pipeline): Jenkins
checks out the configured GitHub repository automatically before executing the
stages in the `Jenkinsfile`. That job-level SCM configuration (repository URL,
credentials, branch specifier) is set in Jenkins itself, not in this file, so
it is not visible from the repository.

Configuration details (Jenkins job name, exact repository URL/credential used
by the job, branch strategy) were not retained.

## Notes

For webhook-triggered builds specifically, see [webhooks.md](webhooks.md).
