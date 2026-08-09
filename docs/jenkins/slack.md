# Slack

## Role in this deployment

Slack was used to receive build/pipeline notifications as part of this
hands-on project.

## Important note on repository evidence

Unlike the other stages documented under `docs/jenkins/`, the current
[`Jenkinsfile`](../../Jenkinsfile) in this repository **does not contain a
Slack notification step** (no `slackSend` call or equivalent `post` block).
This page documents Slack notifications as a component I configured and used,
based on my own confirmation — not because it's visible in the current
pipeline script. It's possible the notification step was configured via a
Jenkins-side plugin/global configuration rather than committed to this
`Jenkinsfile`, or was present in a version of the pipeline that wasn't
retained.

## Configuration

Exact configuration (Slack workspace/channel, which pipeline events triggered
a notification, credential/webhook used) was not retained. No Slack webhook
URLs, tokens, or credentials are included in this documentation.

## Notes

Confirmed as used as part of this hands-on project; not evidenced by the
current `Jenkinsfile` contents.
