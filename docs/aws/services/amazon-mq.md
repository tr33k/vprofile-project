# Amazon MQ

_Status: used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

Amazon MQ provided the managed RabbitMQ broker backing the application,
replacing the local `rmq01` RabbitMQ VM configured in
[`application.properties`](../../../src/main/resources/application.properties)
(`rabbitmq.address=rmq01`, `rabbitmq.port=5672`).

## Configuration

| Item | Value |
|---|---|
| Engine | RabbitMQ |
| Engine version | Not retained after teardown |
| Broker instance type | Not retained after teardown |
| Deployment mode | Not retained after teardown |
| Region / AZ(s) | Not retained after teardown |
| VPC / Subnet(s) | Not retained after teardown |
| Security group(s) | see [Security Groups](security-groups.md) |
| Endpoint | Not retained after teardown |

## Notes

None beyond the above.
