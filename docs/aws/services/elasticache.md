# ElastiCache

_Status: used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

ElastiCache provided the managed Memcached cache backing the application,
replacing the local `mc01` active/`127.0.0.2` standby Memcached hosts
configured in
[`application.properties`](../../../src/main/resources/application.properties)
(`memcached.active.host`, `memcached.standBy.host`).

## Configuration

| Item | Value |
|---|---|
| Engine | Memcached |
| Node type | Not retained after teardown |
| Number of nodes | Not retained after teardown |
| Region / AZ(s) | Not retained after teardown |
| VPC / Subnet group | Not retained after teardown |
| Security group(s) | see [Security Groups](security-groups.md) |
| Endpoint(s) | Not retained after teardown |

## Notes

None beyond the above.
