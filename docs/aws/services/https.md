# HTTPS

_Status: configured and used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

HTTPS was configured for the public endpoint, terminated at
[CloudFront](cloudfront.md) and/or the [ALB](alb.md), so traffic between the
client and AWS edge/load balancer was encrypted.

## Configuration

| Item | Value |
|---|---|
| Certificate authority | Not retained after teardown |
| Domain(s) covered | Not retained after teardown |
| Termination point | Not retained after teardown |
| HTTP → HTTPS redirect | Not retained after teardown |
| Minimum TLS version / policy | Not retained after teardown |

## Notes

None beyond the above.
