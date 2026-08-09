# AWS Deployment — Overview

This documents a personal hands-on deployment of the VProfile application on AWS,
completed as a portfolio/learning exercise. It is separate from the original
project's Vagrant/local provisioning setup (`vagrant/`, `ansible/`), which remains
untouched as the original author's local/on-prem reference environment.

## Deployment Status

> **This AWS environment is no longer running.** All resources described in this
> section were deployed as part of a personal hands-on exercise and were later
> deleted to avoid ongoing AWS charges. This documentation describes what was
> built and configured, not a currently active system. Nothing here should be
> read as describing production use, business traffic, uptime, cost, or
> performance — none of that was measured or is claimed.

## Why these services

The application has fixed infrastructure dependencies, visible in
[`src/main/resources/application.properties`](../../src/main/resources/application.properties)
and the project [README](../../README.md):

- a MySQL database (`jdbc.url=jdbc:mysql://db01:3306/accounts`)
- a Memcached cache, with active/standby hosts (`memcached.active.host`, `memcached.standBy.host`)
- a RabbitMQ broker (`rabbitmq.address=rmq01`)
- a servlet container (Tomcat) serving the built WAR

On AWS, each of these local/Vagrant-provisioned components has a managed-service
equivalent. All of the AWS services below were deployed and used during this
project:

| Local component (Vagrant/Ansible) | AWS service used |
|---|---|
| `db01` (MySQL on EC2/VM) | **RDS** (MySQL) |
| `mc01` (Memcached on EC2/VM) | **ElastiCache** (Memcached) |
| `rmq01` (RabbitMQ on EC2/VM) | **Amazon MQ** (RabbitMQ engine) |
| Tomcat app server(s) | **EC2** instances (CentOS 9) in an **Auto Scaling** group |
| Single nginx/LB entrypoint | **Application Load Balancer** |
| — (not present locally) | **S3** — object storage |
| — (not present locally) | **CloudFront** — CDN in front of the app/static content |
| — (not present locally) | **Route 53** — DNS for the public domain |
| — (not present locally) | **CloudWatch** — metrics, logs, alarms |
| — (not present locally) | **Security Groups** — network access control per tier |
| — (not present locally) | **HTTPS** — TLS termination for the public endpoint |

Exact configuration values (region, instance sizes, resource names/IDs, etc.)
were not retained after the environment was torn down. Each per-service page
under [`services/`](services/) states plainly which facts are confirmed and
which are not retained.

## Architecture

The diagram below reflects the architecture as it was deployed during this
hands-on project. **The environment has since been torn down** — see
[Deployment Status](#deployment-status) above. Fine-grained routing details
(e.g. whether CloudFront's only origin was the ALB, or S3 as well) were not
retained after teardown; the diagram shows the general, confirmed shape of the
deployment rather than an exact, currently-verifiable topology.

```mermaid
flowchart TD
    User([User]) --> R53[Route 53<br/>DNS]
    R53 --> CF[CloudFront<br/>CDN + HTTPS]
    CF --> ALB[Application Load Balancer<br/>HTTPS listener]
    CF -.static assets.-> S3[(S3 Bucket)]

    ALB --> ASG[Auto Scaling Group]
    subgraph ASG_group[" "]
        ASG --> EC2A[EC2: Tomcat app instance]
        ASG --> EC2B[EC2: Tomcat app instance]
    end

    EC2A --> RDS[(RDS<br/>MySQL)]
    EC2B --> RDS
    EC2A --> EC[ElastiCache<br/>Memcached]
    EC2B --> EC
    EC2A --> MQ[Amazon MQ<br/>RabbitMQ]
    EC2B --> MQ

    CW[CloudWatch<br/>metrics / logs / alarms] -.monitors.-> ASG
    CW -.monitors.-> RDS
    CW -.monitors.-> EC
    CW -.monitors.-> MQ

    SG[Security Groups] -.restricts access between.- ALB
    SG -.restricts access between.- ASG_group
    SG -.restricts access between.- RDS
    SG -.restricts access between.- EC
    SG -.restricts access between.- MQ
```

## Per-service documentation

- [EC2](services/ec2.md)
- [Application Load Balancer](services/alb.md)
- [Auto Scaling](services/auto-scaling.md)
- [RDS](services/rds.md)
- [Route 53](services/route53.md)
- [S3](services/s3.md)
- [CloudFront](services/cloudfront.md)
- [CloudWatch](services/cloudwatch.md)
- [ElastiCache](services/elasticache.md)
- [Amazon MQ](services/amazon-mq.md)
- [Security Groups](services/security-groups.md)
- [HTTPS](services/https.md)
