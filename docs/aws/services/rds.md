# RDS

_Status: deployed and used (MySQL). The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

RDS provided the managed MySQL database backing the application, replacing the
local `db01` MySQL VM. The schema/data is the same `accounts` database used
locally — see
[`src/main/resources/db_backup.sql`](../../../src/main/resources/db_backup.sql),
which the project [README](../../../README.md) documents as the dump imported
via:

```
mysql -u <user_name> -p accounts < db_backup.sql
```

The app's JDBC configuration (`jdbc:mysql://db01:3306/accounts`, in
[`application.properties`](../../../src/main/resources/application.properties))
points at the `db01` hostname locally; in the AWS deployment this was pointed at
the RDS endpoint instead.

## Configuration

| Item | Value |
|---|---|
| Engine | MySQL |
| Engine version | Not retained after teardown |
| Instance class | Not retained after teardown |
| Region / AZ / Multi-AZ | Not retained after teardown |
| Storage | Not retained after teardown |
| VPC / Subnet group | Not retained after teardown |
| Security group(s) | see [Security Groups](security-groups.md) |
| Endpoint | Not retained after teardown |
| Database name | `accounts` |
| Backup retention | Not retained after teardown |

## Notes

Exact import steps and connection-string update details were not recorded
before the AWS environment was torn down.
