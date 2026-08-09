# Route 53

_Status: used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

Route 53 provided public DNS for the application's domain, routing traffic to
[CloudFront](cloudfront.md) and/or the [ALB](alb.md).

## Configuration

| Item | Value |
|---|---|
| Hosted zone | Not retained after teardown |
| Domain name | Not retained after teardown |
| Record(s) | Not retained after teardown |
| Routing policy | Not retained after teardown |

## Notes

None beyond the above.
