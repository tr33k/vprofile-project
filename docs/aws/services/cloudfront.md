# CloudFront

_Status: deployed and used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

CloudFront was used as a CDN in front of the application and/or
[S3](s3.md) static content, providing edge caching and serving as an HTTPS
termination point reached via [Route 53](route53.md).

## Configuration

| Item | Value |
|---|---|
| Distribution domain | Not retained after teardown |
| Origin(s) | Not retained after teardown |
| Viewer protocol policy | Not retained after teardown |
| Cache behavior(s) | Not retained after teardown |
| TLS certificate | see [HTTPS](https.md) |

## Notes

None beyond the above.
