# CloudWatch

_Status: used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

CloudWatch was used for monitoring across the deployment: [EC2](ec2.md)/
[Auto Scaling](auto-scaling.md), [RDS](rds.md), [ElastiCache](elasticache.md),
and [Amazon MQ](amazon-mq.md), plus application/instance logs.

## Configuration

| Item | Value |
|---|---|
| Log group(s) | Not retained after teardown |
| Metrics tracked | Not retained after teardown |
| Alarms | Not retained after teardown |
| Alarm actions | Not retained after teardown |
| Dashboards | Not retained after teardown |

## Notes

No specific metrics, alarm thresholds, or dashboard configurations were
recorded before the AWS environment was torn down.
