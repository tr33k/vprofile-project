# GitHub Webhooks

## Role in this deployment

A GitHub webhook triggered Jenkins builds automatically on repository changes,
so the pipeline ran without needing to be started manually for each commit.

## Configuration

Like the SCM checkout (see [github.md](github.md)), webhook-triggered builds
are configured at the Jenkins job level (e.g. the "GitHub hook trigger for
GITScm polling" build trigger, or an equivalent), and on the GitHub repository
side (Settings → Webhooks). Neither the webhook URL nor any trigger
configuration is present in the [`Jenkinsfile`](../../Jenkinsfile) itself, and
none of that configuration was retained — no webhook URLs, secrets, or job
names are included here.

## Notes

Confirmed as used as part of this hands-on project. Configuration details
were not retained.
