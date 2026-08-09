# Auto Scaling

_Status: configured and used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

Auto Scaling managed the pool of [EC2](ec2.md) app-tier instances behind the
[ALB](alb.md), replacing the fixed single-VM app tier from the local Vagrant
setup with a group capable of growing/shrinking with load and self-healing on
instance failure.

## Configuration

| Item | Value |
|---|---|
| Launch template / config | Not retained after teardown |
| Min / Desired / Max capacity | Not retained after teardown |
| VPC / Subnets (AZs) | Not retained after teardown |
| Attached target group | see [ALB](alb.md) |
| Scaling policy | Not retained after teardown |
| Health check type | Not retained after teardown |

## Notes

The exact scaling metric/thresholds used were not recorded before the AWS
environment was torn down.
