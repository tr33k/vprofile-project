# EC2

_Status: deployed and used. The AWS environment has since been torn down — see [Deployment Status](../README.md#deployment-status)._

## Role in this deployment

EC2 hosted the application tier: instances ran the Tomcat servlet container
serving the built VProfile WAR (`mvn clean install` output, per the
[Jenkinsfile](../../../Jenkinsfile) `BUILD` stage). This is the AWS equivalent of
the `app01`/Tomcat VM in the Vagrant/Ansible setup
([`ansible/tomcat_setup.yml`](../../../ansible/tomcat_setup.yml),
[`ansible/vpro-app-setup.yml`](../../../ansible/vpro-app-setup.yml)), run as EC2
instances managed by an Auto Scaling group instead of a single static VM.

## Configuration

| Item | Value |
|---|---|
| Operating system | CentOS 9 |
| Region / AZ(s) | Not retained after teardown |
| AMI | Not retained after teardown |
| Instance type | Not retained after teardown |
| VPC / Subnet(s) | Not retained after teardown |
| Security group(s) | see [Security Groups](security-groups.md) |
| IAM instance role | Not retained after teardown |
| User data / bootstrap | Not retained after teardown |

## Notes

The CentOS 9 choice for EC2 is consistent with this repository's own Vagrant
configuration, which was updated to the `generic/centos9s` box (see this repo's
commit history for `vagrant/*/Vagrantfile`). Further setup detail (AMI/instance
sizing, exact bootstrap steps) was not recorded before the AWS environment was
torn down.
