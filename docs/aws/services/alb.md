# Application Load Balancer (ALB)

_Status: deployed and used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

The ALB was the single public entry point for HTTP(S) traffic, distributing
requests across the Tomcat instances in the [Auto Scaling](auto-scaling.md)
group and terminating [HTTPS](https.md). This replaced the single-host access
pattern used locally, where Tomcat (or nginx, per `vagrant/*/nginx.sh`) is
reached directly.

## Configuration

| Item | Value |
|---|---|
| Region / AZ(s) | Not retained after teardown |
| Scheme | Not retained after teardown |
| Listeners | Not retained after teardown |
| Target group | Not retained after teardown |
| VPC / Subnets | Not retained after teardown |
| Security group(s) | see [Security Groups](security-groups.md) |
| TLS certificate | see [HTTPS](https.md) |

## Health checks

Exact health check path, expected response code, and interval/threshold
settings were not retained after the AWS environment was torn down.

## Notes

None beyond the above.
