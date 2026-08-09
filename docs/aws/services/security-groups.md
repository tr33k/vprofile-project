# Security Groups

_Status: configured and used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

Security groups provided network-level access control between tiers: the
[ALB](alb.md), [EC2](ec2.md) app instances, [RDS](rds.md),
[ElastiCache](elasticache.md), and [Amazon MQ](amazon-mq.md) each sat behind
their own security group, restricting inbound access to the tier immediately in
front of them.

## Configuration

Exact security group names, rule sets, and port/source mappings were not
retained after the AWS environment was torn down.

## Notes

None beyond the above.
